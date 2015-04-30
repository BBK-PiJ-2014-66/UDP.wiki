# Coursework assignment 5 - TCP and UDP 

## Testing & Improvement

### Strategy
Because the assignment involved producing applications to play back audio and send / receive signalling and
audio data using TCP/UDP between separate applications it was decided to avoid using unit tests. On reflection some unit testing may have been useful but it was decided to concentrate on practical testing.


* See [uk.fictitiousurl.audiorelay](https://github.com/BBK-PiJ-2014-66/UDP/tree/master/src/uk/fictitiousurl/audiorelay) package for the code.

### Testing procedure

Start by using a single host. The project is located in directory `~/msc/UDP`. Open 3 terminal windows:
* in the first terminal run the Server by:
```
cd ~/msc/UDP
java -cp bin uk/fictitiousurl/audiorelay/Server
```

  * in the 2nd terminal run the Sending Client by:
```
cd ~/msc/UDP
java -cp bin uk/fictitiousurl/audiorelay/Client
```

* in the 3rd terminal run and additional Client that will receive using the same commands:
```
cd ~/msc/UDP
java -cp bin uk/fictitiousurl/audiorelay/Client
```

### Is there a "skipping" problem?
* The first working version ([code](https://github.com/BBK-PiJ-2014-66/UDP/tree/b954c7f3296f1c7dc4fce91e37d311a3457c0d42/src/uk/fictitiousurl/audiorelay)) 9 seconds Bach audio plays 
* There is some problem where a chunk is skipped (I think). Difficult to diagnose what happens by listening.
* So instead write a [hashCode() method in AudioRecord](https://github.com/BBK-PiJ-2014-66/UDP/commit/176dc09f80ca45d867fbe0cfcb8e5ad4c4d25b7a)  and print this hashCode for both the sender and receiver. Difficult to follow hashCode so write method  `int Client.hashcode2sequence(int hashcode)` to convert to
a sequence number resulting log in [commit](https://github.com/BBK-PiJ-2014-66/UDP/commit/f919cdb75de9133e58f53a4e8e2cf19116d492ce) show there is no "skipping" problem.
* So localhost receiving client gets the audio in the correct sequence. 

### Diagnose transmission delay
* The slightly choppy audio is therefore due to the "get audio chunk", "play audio chunk", "get audio chunk", "play audio chunk", ... cycle.
* Diagnose how long the "get audio chunk" takes.
* _Result_ for localhost receiving and transmitting clients the delay is 0 or 1 millseconds (see [commit message](https://github.com/BBK-PiJ-2014-66/UDP/commit/5c962672010b5951680844d073696cc03c6f0799)). So not significant.
* _Conclusion_ Listening again to the original what I thought was choppy audio was the cello repeating double stops. 

### How to improve audio: buffering
The slight transmission delay and opening and closing of the audio line causes a little click. It would be better to keep the line open and have a separate thread that just plays the audio from a buffer that holds the next audio chunk to play. The buffer could be extended to hold a seconds audio so that transmission delays and slight interruptions do not matter.


### Advanced testing: transmitting and receiving to other machines on an intranet 
* The Client program has an optional argument to connect to a server other than `localhost`. So to connect to a Server running on host `192.168.0.10` it can be run:
 
```
$ java -cp bin uk/fictitiousurl/audiorelay/Client 192.168.0.10
log: connected to host 192.168.0.10 port number 7777
log: asking for ID
log_id_8: got back valid ID = '8'
log_id_8: asking for mode
log_id_8: mode is RECEIVER
log_id_8: audio format received as PCM_SIGNED 12000.0 Hz, 16 bit, stereo, 4 bytes/frame, little-endian
log_id_8: UDP connection to /192.168.0.10 port number 7788
log_id_8 received new audio chunk, sequence 8 transmission delay 1 millisecs . Now play chunk.
log_id_8 received new audio chunk, sequence 9 transmission delay 1 millisecs . Now play chunk.
log_id_8 received new audio chunk, sequence 1 transmission delay 1 millisecs . Now play chunk.
```
* To test whether how the Client Server worked the following 3 hosts were used on a home network:
 * Windows 8 computer `win8` with `wired` ethernet connection to router, using a TP-Link mains powerline adapter.
 * Ubuntu 12.04 Linux virtual machine `linA` (running on `win8` using VMWARE Workstation 11.0), connection to router is `bridged` sharing the `wired` ethernet with `win8`
 * Ubuntu 12.04 Linux virtual machine `linB` (running on a windows 7 laptop using VMWARE workstation). Connection to the router was either through `wired` powerline adapter or via wireless connection (using the windows 7 connection and NAT).

*Results*
* Ran the Server on linux machine `linA` and running the first/transmitting client on `linB` using a wired ether connection. 
  * The transmission to the server was robust - the connection working for > 30 minutes.
  * Running a receiving Client on `linA` (same host as Server) was robust connection remaining up for over 5 minutes with no problems in sequence of received chunks. Transmission delay 0 or 1 millisecs.
  * Running a receiving Client on `linB` (same host as transmitter) worked for about 30 seconds before freezing. Transmission delay reported as 6 to 8 millisecs. About 50% time missed chunk in 1 ...9 (the sequence going 5,6,8).
  * Running a receiving Client on `win8` worked for over 5 minutes without freezing but loads of missing of missing chunks. Typically happens once per 1 ... 9. Transmission delay 1 to 3 millisecs.

* run Server and transmitting client `on win8`
   * receiving client on `win8` getting skipping problem about 2/3 of the time in 1 ...9.
   * This is different from linux where skipping never (maybe very rarely) happens for local connection. 
* Run Server and transmitting client on `linA`
  * receiving client on `linA` robust no problem or missed chunks for over 5 minutes, transmission delay 0,1 millisecs
  * receiving client on `win8` robust but skipping about 1/3 of the time. transmission delay 0,1 millisecs 1 to 6 millisecs.
  * receiving client on `linB` (wired) stays up for around 30 seconds before freezing. Skips about 50% of the time. transmission delay 5 to 15 milliseconds. 
  * receiving client on `linB` (wireless) stays up for around 30 seconds before freezing. Skips about 50% of the time. transmission delay 18 to 140 milliseconds. 

----------------
 
### Dealing with `linB` freezing
* In the test described in the [previous section](#advanced-testing-transmitting-and-receiving-to-other-machines-on-an-intranet) the receiving client on remote linux host `linB`  would consistently freeze after 30 seconds and not get back a UDP packet from the server.
* _first idea_ The freezing is caused by the connection to linux missing UDP packets that are never retransmitted? A solution for this might be to [set timeout for socket receive](http://stackoverflow.com/questions/10055913/set-timeout-for-socket-receive). Adapted code to set a timeout to receive the packet and if there is a timeout to send a new request to the server to send a new one [see commit](https://github.com/BBK-PiJ-2014-66/UDP/commit/c791b1d9ce59da8a97d1bfcdb3b893030426d287). The timeout works and a new request is sent to the server that sends a new UDP packet **but the packet never arrives**, so the Server client times out again and sends a new request. This results in a never ending loop [see commit message](https://github.com/BBK-PiJ-2014-66/UDP/commit/c791b1d9ce59da8a97d1bfcdb3b893030426d287).
* _2nd idea_ So what is happening is that after 30 seconds the client is unable to receive UDP packets from the server. Thinking about this it is important to note that `linB` is a virtual machine that connects to the intranet via a VMware NAT connection. NAT stands for [Network Address Translation](http://en.wikipedia.org/wiki/Network_address_translation) and allows multiple clients to share the same internet or other connection (it is commonly used in domestic internet routers). It turns out that [VMWare has a `udp timeout` that is the `Number of minutes to keep the UDP mapping for the NAT`](https://www.vmware.com/support/ws45/doc/network_nat_details_ws.html)  and this is set to 30 seconds. So it makes sense why no UDP packet arrives back after 30 seconds. Currently only a single UDP request is sent from the receiving client to the server so that it can get the return address. 
* So alter program to resend "HELLO" via UDP in the audio request loop so that the UDP connection is kept open [see commit](https://github.com/BBK-PiJ-2014-66/UDP/commit/5faceb39cdc28663ad75c1f88d84a8cf55c2a14f). The alteration works, so client `linB` keeps its connection and plays audio for over 30 minutes via a wireless connection. Interestingly enough during the test there were two UDP timeouts and retransmissions observed, with successful recovery after each, so that missed UDP packets are not catastrophic. 

**Conclusion to this section: have successfully dealt with problems encountered with NAT UDP timeout and missed UDP packets**

----------------

### Skipping problem found for windows
* In the tests described in the [above](#advanced-testing-transmitting-and-receiving-to-other-machines-on-an-intranet) a problem was with localhost playback on windows that did not occur on linux. This was that the audio skipped - missing playing a one second audio chunk.
*  Q: Is the playback on windows taking a lot longer than the chunk duration?
* To look into this introduce timing diagnostics [see commit](https://github.com/BBK-PiJ-2014-66/UDP/commit/c791b1d9ce59da8a97d1bfcdb3b893030426d287) to examine how long it takes to play a "chunk" in a windows compared to linux.
* Result: linux is taking between 963 and 1013 millisecs to play a 1 sec chunk
but windows is taking between 1063 and 1178 millisecs (see [logs](https://github.com/BBK-PiJ-2014-66/UDP/commit/c791b1d9ce59da8a97d1bfcdb3b893030426d287)). So as the audio clip available in the server alters every second this explains why there is a skip every 10 to 20 seconds as observed.
* **Unfortunately run out of time so have to leave project alone** but the next thing I would try would be to alter the playback to keep the `audioLine` open while playings, rather than [opening and closing it for each clip as done at present](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/audiorelay/AudioUtils.java#L102)