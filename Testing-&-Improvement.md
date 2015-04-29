# Coursework assignment 5 - TCP and UDP 

## Testing & Improvement
* See [uk.fictitiousurl.audiorelay](https://github.com/BBK-PiJ-2014-66/UDP/tree/master/src/uk/fictitiousurl/audiorelay) package for the code.

### Testing procedure

* Start by using a single host. The project is located in directory `~/msc/UDP`. Open 3 terminal windows:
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

