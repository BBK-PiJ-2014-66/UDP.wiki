# Coursework assignment 5 - TCP and UDP 

## Implementation
* See [uk.fictitiousurl.audiorelay](https://github.com/BBK-PiJ-2014-66/UDP/tree/master/src/uk/fictitiousurl/audiorelay) package for the code.

### First stage: signalling using TCP
* First stage was to adapt `KKMultiServer` example (see [[Development work|Development work]]) to produce the basic Server that uses threads to support multiple connections and tells the first one it is the sender. [Code at this point](https://github.com/BBK-PiJ-2014-66/UDP/tree/4fa71b696235278dc37945c7340e3583ef4c649e/src/uk/fictitiousurl/audiorelay) particularly:
  * [Server](https://github.com/BBK-PiJ-2014-66/UDP/blob/4fa71b696235278dc37945c7340e3583ef4c649e/src/uk/fictitiousurl/audiorelay/Server.java) _(at this point)_ is the *Server main*. That listens for clients on TCP and then launches:
  * [ServerClientHandling](https://github.com/BBK-PiJ-2014-66/UDP/blob/4fa71b696235278dc37945c7340e3583ef4c649e/src/uk/fictitiousurl/audiorelay/ServerClientHandling.java)  _(at this point)_ to handle the client sending an id
  * [Client](https://github.com/BBK-PiJ-2014-66/UDP/blob/4fa71b696235278dc37945c7340e3583ef4c649e/src/uk/fictitiousurl/audiorelay/Client.java) _(code at this point)_ just gets id.

### 2nd stage: Client_sender loading audio files 
* See [[Development work|Development work]] for preliminary work for loading audio.
* Created a Class 
[AudioRecord](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/AudioRecord.java) 
to handle audio "record"'s, that is short <1 sec chunks of audio in a file. 
* For test audio use nine * 1 second of Bach, see [[Development work#test-audio-data|Development work#test-audio-data]] for details.
* Adapt [Client sender method](https://github.com/BBK-PiJ-2014-66/UDP/blob/c6e5521c397b40f10a2b12e440c74a098d2493f1/src/uk/fictitiousurl/audiorelay/Client.java#L105) _(code at this point)_ to load the Bach audio.

### 3rd stage: send audio from Client_sender to Server.
* There are two parts to the audio record:
  * A byte array that can be transferred by UDP as demonstrated in [[Development-work: transmitting audio by udp|Development-work#transmitting-audio-by-udp]]
  * An `AudioFormat` that is required remains constant for all sounds to be played. This needs to reliably be transmitted at the start of the process.
* First idea for sending the `AudioFormat` was to use Java Serialization and Base64 encoding, as used in [coursework 4](https://github.com/BBK-PiJ-2014-66/cw4). Developed [AudioUtils audioFormat2String](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/AudioUtils.java#L120) but approach unsuccessful as `AudioFormat` is not Serializable (see [commit message](https://github.com/BBK-PiJ-2014-66/UDP/commit/f1755ad28c48b9cb0c3bf58ce802d0792b048e53)). So strip code out.
* Instead send and recieve each field that makes up the format, see [AudioFormat API](http://docs.oracle.com/javase/7/docs/api/javax/sound/sampled/AudioFormat.html) _done_ see [commit](https://github.com/BBK-PiJ-2014-66/UDP/commit/848a497d65348de737ac64ff4af86cced20f3d14).
* Once the format has been transferred set up a UDP connection. N.B. decided to use a separate server UDP port for each `ServerClientHandling` thread and `Client`. Each client has an `int id` so use port 7800 for `Client 0` the sender, use port 7801 for `Client 1`.
* The UDP transfer of the audio byte array was straightforward adapting approach already tested in  [[Development-work: transmitting audio by udp|Development-work#transmitting-audio-by-udp]]. Temporarily for testing purposes have Server play the audio back. Test works getting the 9 second loop of Bach playing back over the speaker, see [commit](https://github.com/BBK-PiJ-2014-66/UDP/commit/58f238cb76f4d174bf1689e4771583bfb6c0023f)

### 4th Stage Server stores received audio 

Server now stores the received audio in [AudioStore](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/AudioStore.java) and then sleeps for the duration of the audio chunk before asking for the next.  So Server is silent (as it should be).

### 5th Stage Server sends audio to Receiver Client(s)

* Adapt the already written procedures. 
* Deal with it in the methods `receiver()` in [ServerClientHandling](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/ServerClientHandling.java#L159) and [Client](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/Client.java#L185)
* Start by sending the `AudioFormat` to the Client. Separate out the already written code for sending and receiving into [AudioUtils#sendAudioFormatDownTCP](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/AudioUtils.java#L120) and [AudioUtils#receiveAudioFormatFromTCP](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/AudioUtils.java#L142)
 * then server waits for TCP instruction *send* before sending the current audio clip stored in [AudioStore](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/AudioStore.java) as a UDP datagram. 
 * [first working version code](https://github.com/BBK-PiJ-2014-66/UDP/tree/b954c7f3296f1c7dc4fce91e37d311a3457c0d42/src/uk/fictitiousurl/audiorelay)
 * _success_ a single receiving client plays audio. But I am not sure whether and how often there is "skipping" where a chunk is missed. Look into this on [[Testing & Improvement|Testing & Improvement]] wiki page
