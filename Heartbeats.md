Panda supports heartbeats.  This is accomplished by sending a Panda Packet where messageCount=0.  

**Header**
```
------------------------------
| HL | SR | SEQ# | MSG COUNT |
------------------------------
```
HL - see: [Header Length](https://github.com/Clearpool/Panda/wiki/Multicast-Message-Framing#hl---header-length)

SR - see: [Supports Retransmission](https://github.com/Clearpool/Panda/wiki/Multicast-Message-Framing#sr---supports-re-transmission)

SEQ# - previous sequence number + 1

MSG Count - 0