Welcome to the server wiki!

The server (so far) has a rather simple structure.


### Overview
The main class `RasperryLife.java` spawns two threads containing `RBLSocketServer.java` and `RBLWebSocketServer.java`. These are responsible for accepting clients on the ports defined in `Config.java` (by default). 
`Additionally the main class instantiates the [SerialConnector](SerialConnector) which is resposible for handling messages from modules.`This implementation will change``

When a client connects, the accepting server will delegate it to the ClientHandler (`ClientHandler.java` accessible as a singleton class) which will perform further preparations such as authenticating and registering the client in the system.

Every SocketClient (`SocketClient.java`) has its own thread for receiving messages. Every WebSocketClient will be triggered by the WebServer instance and `RBLWebSocketHandler.java` as it receives a new message.

Every message will pass through an instance of the [ProtobufMessageHandler](ProtobufMessageHandler) which will further execute any instruction sent.


