# Coursework assignment 5 - TCP and UDP 

## Next steps
* The project works in that it demonstrates audio playback to multiple clients/
* But there are many things that could be improved.
* Sorting out the [[Skipping problem found for windows|Testing-&-Improvement#skipping-problem-found-for-windows]] is the first thing to do.
* Then need to deal with "fall back" procedures for instance what to do when the sending client stops, as instructed in the [The assignment sheet](http://bbk-pij-2014-66.github.io/UDP/udp.pdf).
* Then implementing a buffering system so that audio can be played back while more is received. This might well involve the receiving client launch a thread to play back audio stored in a local buffer (a queue).
* I would consider dropping UDP transmission of audio and send everything using TCP.
* It would also be great to deal with proper audio tracks (for instance files) reading these and working out a way to "chunk" the audio to transmit.
* How about getting audio from the microphone instead?
* This comes on to audio compression techniques. Currently audio is being sent uncompressed but it would make sense to look into java support for compression methods.
* In the end it would be fun to test a system over the internet.

