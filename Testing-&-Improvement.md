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

### Diagnose skipping problem
* The first working version ([code](https://github.com/BBK-PiJ-2014-66/UDP/tree/b954c7f3296f1c7dc4fce91e37d311a3457c0d42/src/uk/fictitiousurl/audiorelay)) 9 seconds Bach audio plays 
* There is some problem where a chunk is skipped (I think). Difficult to diagnose what happens by listening.
* So instead write a [hashCode() method in AudioRecord](https://github.com/BBK-PiJ-2014-66/UDP/commit/176dc09f80ca45d867fbe0cfcb8e5ad4c4d25b7a) 



