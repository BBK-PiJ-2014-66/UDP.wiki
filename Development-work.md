# Coursework assignment 5 - TCP and UDP 

## Development work
* This page keeps a record of the background work used to explore the different technologies used to tackle the problem.
* The code examined/developed is recorded in the [uk.fictitiousurl.development](https://github.com/BBK-PiJ-2014-66/UDP/tree/master/src/uk/fictitiousurl/development) package

### TCP (for the signalling)
* Look at https://bitbucket.org/keithmannock/pij14-15/ `network` project
* Then work through the **The Java™ Tutorial: [All About Sockets](http://docs.oracle.com/javase/tutorial/networking/sockets/index.html)** as this seems very relevant
  * Initial simple TCP echo server [EchoServer.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/EchoServer.java) and client [EchoClient.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/EchoClient.java) work fine.
  * This is extended to a "knock-knock" server that supports multiple clients using separate threads [KKMultiServer](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/KKMultiServer.java) and [KKMultiServerThread](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/KKMultiServerThread.java). 
  * This looks very close to the signalling part of the problem set. So adapt and use for the first stage of the [[Implementation|Implementation]]

### Audio playback from a file
* Now need to start working on the audio side
* Some small audio files to play would be useful https://evolution.voxeo.com/library/audio/prompts/alphabet/index.jsp has the a `.wav` file for each letter of the alphabet.
* http://www.codejava.net/coding/how-to-play-back-audio-in-java-with-examples looks useful
  * had to convert audio files to aiff to get them to play back
  * [AudioPlayerExample1.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/AudioPlayerExample1.java) uses clip works but only plays one sound
  * 2nd example looks more useful for our purposes, alter it so it plays A, B, C ten times [AudioPlayerExample2.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/AudioPlayerExample2.java) _works fine can play back looping audio_
* We want to be able read a file's contents into memory and play it back after it is transferred to another machine. So working from  `AudioPlayerExample2` and produce [AudioHandling.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/AudioHandling.java).
* To make things easier to handle create an object to handle audio records [AudioRecord](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/AudioRecord.java) (in implementation package `audiorelay`). Simple test of the playback from a file [AudioRecordTest](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/AudioRecordTest.java) works fine, playing sound through speakers (difficult to unit test this).

### test audio data.
* originally used A, B and C sounds downloaded from [https://evolution.voxeo.com/library/audio/prompts/alphabet/index.jsp]([https://evolution.voxeo.com/library/audio/prompts/alphabet/index.jsp) but hearing a metallic voice saying A, B, C, A, B, C, A, B, C ... was rather annoying. And in case the audio is low quality and any gaps no obvious.
* So decided to use a short musical "clip". To avoid copyright issues use the first 9 seconds from http://en.wikipedia.org/wiki/File:JOHN_MICHEL_CELLO-J_S_BACH_CELLO_SUITE_1_in_G_Prelude.ogg the used sox to create 9 separate .wav files one for each of the first 9 seconds. 
  * Data committed in [audioFiles](https://github.com/BBK-PiJ-2014-66/UDP/tree/master/audioFiles) directory
  * Test playback of the 9 separate files one after the another using  [AudioRecordTest](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/AudioRecordTest.java)
 * result is fine slight click every second a bit like a small scratch on a vinyl record.


### UDP (for streaming data)
* We are required to stream audio by UDP, so lets first try out UDP
* start using Keith's UDP example client server that does echo https://bitbucket.org/keithmannock/pij14-15/src/657d73cc0adf/network/src/udp/?at=master
  * add some more logging information. Conclusion the UDP server allows multiple clients to connect. The return port keeps track of which client is which [details in commit message](https://github.com/BBK-PiJ-2014-66/UDP/commit/4b4bc2a8701610f1358598acf4613f19caeee954)

### transmitting audio by UDP
* Before working on the actual problem set it seems to make sense to write a server that plays an audio file to a single client. Wrote 
[TestAudioServer](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/TestAudioServer.java) and 
[TestAudioClient](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/TestAudioClient.java).  
  ** Extended to play A, B, C sounds/
These work fine, see [commit message](https://github.com/BBK-PiJ-2014-66/UDP/commit/112cec3f41c1583b0fc8121eff38e8d98d39a1fc) for details.
* Hack the test programs to transmit and play the nine 1 second Bach clips. [TestAudioServerBach](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/TestAudioServerBach.java) and [TestAudioClientBach](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/TestAudioClientBach.java)
  * problem fails on first attempt [details](https://github.com/BBK-PiJ-2014-66/UDP/commit/0e8def644925351217997e2ddb64d951df6c2dde). The 1 second clips at 44k sampling are 173k long. We are transmitting as a single UDP datagram and its [limit is 64k](http://stackoverflow.com/questions/3396813/message-too-long-for-udp-socket-after-setting-sendbuffersize). Solution resample the Bach clips at 12k. Results in file size of 47k. This works fine. Audio quality is OK with the 1 second clicks.

-------------------

* Having mastered the technology to be used, move on to  the actual project [[Implementation|Implementation]]

