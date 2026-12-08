*ANSWERS*:
2. **Fault Handling Observation** 
***Stopping streaming_server.py** results into:
### streaming_server.py terminal on force shutdown:

Traceback (most recent call last):
  File "/content/grpc_lab/temperature_client.py", line 43, in <module>
    for msg in result:
               ^^^^^^
  File "/usr/local/lib/python3.13/dist-packages/grpc/_channel.py", line 547, in __next__
    return self._next()
           ~~~~~~~~~~^^
  File "/usr/local/lib/python3.13/dist-packages/grpc/_channel.py", line 965, in _next
    raise self
grpc._channel._MultiThreadedRendezvous: <_MultiThreadedRendezvous of RPC that terminated with:
	status = StatusCode.UNAVAILABLE
	details = "Cancelling all calls"
	debug_error_string = "UNAVAILABLE:Cancelling all calls"
>

_MultiThreadedRendezvous is a object returned by server-streaming, and contains details about the connection. 
This signal is considered transient, provides proofs, that, at retry server might be available to continue. 
All the calls were canceled. 
grpc_channel status became UNAVAILABLE

**Timeout** 
In case of configuring the stub with a timeout of only 10 seconds (not enough for interchanging all the messages)
**client throws an error**
grpc._channel._MultiThreadedRendezvous: <_MultiThreadedRendezvous of RPC that terminated with:
	status = StatusCode.DEADLINE_EXCEEDED
	details = "Stream removed (Deadline Exceeded)"
	debug_error_string = "DEADLINE_EXCEEDED:Stream removed (Deadline Exceeded)"
>

Giving clues that the time assigned for communication was exceeded. And cliend gives up the call, closing the stream.
Deadline (timeout) gives a specified time for the connection to leave, and in situations of slow responding servers,
(long computation, I/O operations, might close itself before the server can provide a response.

The channel, stays valid in this situation.
