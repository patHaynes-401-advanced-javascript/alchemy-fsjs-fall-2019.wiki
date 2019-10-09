# Socket.io Namespaces and Rooms

* Socket.io allows you to create different 'namespaces' which helps with limiting the sockets that information is being sent to.

* Within the namespaces, Socket.io allows you to create 'rooms'. Sockets can join and leave these rooms. Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id. This makes it easy to broadcast messages to other sockets.