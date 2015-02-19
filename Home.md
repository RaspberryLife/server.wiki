Welcome to the server wiki!

### Entry point
The server is started by the main class `RaspberryLife`. It starts the `SystemManager` which then starts all other services.
These services are (so far)
* ClientService
* DataBaseService
* EventBusService
* NotificationService
* ScheduleService

### Client connection
When a client connects, the accepting server will delegate it to the ClientService which will perform further preparations such as authenticating and registering the client in the system.

Every `RBLSocketClient` has its own thread for receiving messages. Every `RBLWebSocketClient` will be triggered by the WebServer instance as it receives a new message.

Every message will pass through an instance of the   `ProtobufMessageHandler` which will further handle the incoming message with help of the various resolver classes.

### Serial connection
The serial connection is established via the JSSC library and messages are received and sent through the `SerialConnector` class. Incoming messages are handled by the `SerialMessageHandler`

### Database connection
The database is addressed via the Hibernate library. Java classes representing the database model are found in the package `data.model`.
If a MySQL database exists the `MySQLConnection` will create the initial database and Hibernate will create the tables based on the annotations in the model classes.

### ScheduleService
Scheduling events is handled by the Quartz scheduler library. Events can be fired periodically or based on a fixed schedule. On system start the scheduler will initialize all system jobs as well as the user created logics from the database.

### NotificationService
The notification service is intended to stay in contact with the user. Right now there is only E-Mail notification availiable but in the future push notifications via GCM (Google cloud messaging) is planned.

### EventBusService
The `EventBusService` class is just an access class for the underlying Guava event bus. Classes that depend on event driven behavior have to register initially to receive events. In the future the event bus will enable extensive extension of the RaspberryLife server.

### Authentication
Currently there is no real authentication mechanism. To have a minimal approach anyway, the `NoAuth` class will compare a simple password string.

### Logging
To have a lightweight logging mechanism, the `Log` class proviedes a few methods to print a log to the console. It supports normal messages or messages with exceptions. in the future the log should be written to a file.

### Configuration
The configuration for the server is done via a few config files in the `resource` directory.
Note that for now the database configuration is provided by `hibernate.cfg.xml` for the hibernate library, but the configuration for the MySQL connection is stored in `rbl_config.xml`.
