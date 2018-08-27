To build a remote service you need to create a ``RemoteServerBuilder`` like this:
```Java
final RemoteServerBuilder bld = RemoteServerBuilder.create(hostName, port);
```
You put the host name and port you want to publish the service in the create method of the builder. Now the builder was created.
***
After you create the builder you can add a lot of services and clients. The server contains only a _control service_ that is opened. You need always an own implementation for this service. This is the only exption at the system does not create a proxy cause the logic is absolutly server specific. See how to create a control service. You can add the implementation here:
```Java 
bld.withRemoteControlService(ControlImpl.class, ...);
bld.withRemoteControlService(myControlImpl, ...);
```
You can add one or more implementation or classes with empty constructor (is created atomatically).
***
Now we can add a lot of different client services like _Remote Push Service_ or _Remote Event Service_. The system generates internally a proxy object to call all connected clients at this moment. To add a client, write this:
```Java
bld.withPushClient(PushService.class);
bld.withPushClient(PushService1.class, PushService2.class, ...);
bld.withEventClient(EventService.class);
bld.withEventClient(EventService1.class, EventService2.class, ...);
```
You can see you can add one or more interface classes at one time, too.
***
Optional you can add a model data object. This is an implementation of a client side used _Remote Model_ interface. It is used to push all known data to a new connected client at this moment to initialize the _Remote Model_ in the client with initial data before the client instance can access. You add it so:
```Java
bld.withPushModelData(ModelDataImpl.class, ...);
bld.withPushModelData(myModelDataImpl, ...);
```
You see there are two ways to add _Model Data_ objects: As class with an empty constructor (it will create the model data object automatically) or as a concrete instance.
***
At the end you only must call ``build()`` method to create the _Remote Service_ instance:
```Java
final RemoteServer svr = bld.build();
```
At this time you can use the server instance to act with the server.
***
The next step is to open the server. If the server is opened all needed services are published: _Control Services_, _Registration Service_ (for client registration, __internal only__) and _Keep Alive Service_ (for client keep alive ping, __internal only__):
```Java
try {
  svr.open();
} catch (IOException e) {
  ...
}
```
You need to wrap it with a try / catch block.
***
Now you can act with all methods on the server instance. So you can get a push client proxy or an event client proxy to interact with all connected clients:
```Java
final MyPushService pushService = svr.getBroadcast().getPushClient(MyPushService.class);
pushService.push...
```
```Java
final MyEventService eventService = svr.getBroadcast().getEventClient(MyEventClient.class);
eventService.fire...
```
After you get the client proxy object to can interact on the interface implementations to interact with all clients.
***
At the end you only must close the server. After you close it you cannot reopen this instance:
```Java
try {
  svr.close();
} catch (Exception e) {
  ...
}
```
You see you need a try / catch block, too.