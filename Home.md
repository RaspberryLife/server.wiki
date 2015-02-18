Welcome to the server wiki!

### Basic workflow
When a client connects, the accepting server will delegate it to the ClientHandler (`ClientHandler.java` accessible as a singleton class) which will perform further preparations such as authenticating and registering the client in the system.

Every `SocketClient` has its own thread for receiving messages. Every `WebSocketClient` will be triggered by the WebServer instance as it receives a new message.

Every message will pass through an instance of the [ProtobufMessageHandler](ProtobufMessageHandler) which will further handle the incoming message.
