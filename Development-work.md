# Coursework assignment 5 - TCP and UDP 

## Development work
* This page keeps a record of the background work used to explore the different technologies used to tackle the problem.
* The code examined/developed is recorded in the [uk.fictitiousurl.development](https://github.com/BBK-PiJ-2014-66/UDP/tree/master/src/uk/fictitiousurl/development) package
* Look at https://bitbucket.org/keithmannock/pij14-15/ `network` project
* Then work through the **The Java™ Tutorial: [All About Sockets](http://docs.oracle.com/javase/tutorial/networking/sockets/index.html)** as this seems very relevant
  * Initial simple TCP echo server [EchoServer.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/EchoServer.java) and client [EchoClient.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/EchoClient.java) work fine.
  * This is extended to a "knock-knock" server that supports multiple clients using separate threads [KKMultiServer](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/KKMultiServer.java) and [KKMultiServerThread](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/KKMultiServerThread.java). 
  * This looks very close to the signalling part of the problem set. So adapt and use for the first stage of the [[Implementation|Implementation]]

### Audio
* Now need to start working on the audio side
* Some small audio files to play would be useful https://evolution.voxeo.com/library/audio/prompts/alphabet/index.jsp has the a `.wav` file for each letter of the alphabet.
* http://www.codejava.net/coding/how-to-play-back-audio-in-java-with-examples looks useful
  * had to convert audio files to aiff to get them to play back
  * [AudioPlayerExample1.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/AudioPlayerExample1.java) uses clip works but only plays one sound
  * 2nd example looks more useful for our purposes, alter it so it plays A, B, C ten times [AudioPlayerExample2.java](https://github.com/BBK-PiJ-2014-66/UDP/blob/master/src/uk/fictitiousurl/development/AudioPlayerExample2.java) _works fine_
* We are required to stream audio by UDP. Before trying to do this from the first client it seems to make sense to write a server that plays an audio file to a single client.
  * start using Keith's UDP example client server that does echo https://bitbucket.org/keithmannock/pij14-15/src/657d73cc0adf/network/src/udp/?at=master




* note useful link? https://github.com/rascov/MediaStreamer
