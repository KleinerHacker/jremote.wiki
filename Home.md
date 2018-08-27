# Architecture
JRemote represents a network communication system that supports multi client registration on service with integrated push and control machanism. Client and server instance contains a life cycle model: 

* ``Created`` (After creation / build)
* ``Opened`` (After call ``open()``)
* ``Closed`` (After call ``close()``)

You can only go forward but not backward. So after you close the server or client you cannot reopen the same instance.

## Client Site
### Registration / Keep Alive
A client register itself on server and startup a keep alive system to check that it is registered every time. The client ping the server and get a boolean value that the client is known. If this is not so the client try to re-register itself. If the server connection is lost, the keep alive system try to reconnect every time. This mechanism startup with calling ```open``` method.
### Services / Proxies
A client opens a service to receive push and event calls from server. The push and event services created via proxies they update the _remote model_ and call the _observer_ or _receiver_. This classes are proxies, too. So you can get a _remote model_, _observer_ or _receiver_ via client object. Additional there are one or more client proxies for the _control service_. It allows to call control methods on server to do anything. You get it via client object, too.
## Server Side
### Registration
The server opens a registration and a keep alive service to allow clients to register on server. This both services are implemented as proxies and insert the client in an internal client registry or get it from here. If a client throws an exception the client is disconnected automatically (removed from client registry) to make service more robust. On client side the next ping will get ```false``` so the client must re-register itself.
### Services / Proxies
There are two client proxies for all push and event services. Also the server can call events or update data on clients via this client proxies. If you call on server side a client proxy, all current registered clients are called so the clients are synchron. For each control service the server opens a new service for it. The control service must be implemented manually to do any action. Remember that an action on control service can lead to a push or event call.
## Network Protocol Implementation (Plugin)
You need always a network protocol implementation to say which protocol is used on network base. This runs over the service loader mechanism so you can only use one implementation (can change in future). 

---
To see how to implement it, see examples and descriptions in this wiki.