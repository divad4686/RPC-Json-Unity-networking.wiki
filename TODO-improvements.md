* Create a more complete example with better interface on the client
* Example inheritance from ClientNetworking and ServerNetworking 
* More Unit Tests
* The HandleMessage function in RPCParser receive two callbacks for responses after a request, it is a bit messy, I think it could be improved. I initially did it like this to keep track of the connectionId of clients in the server.