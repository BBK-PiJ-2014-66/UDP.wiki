# Coursework assignment 5 - TCP and UDP 

## Testing & Improvement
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
The server

