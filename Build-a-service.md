To build a remote service you need to create a ``RemoteServerBuilder`` like this:
```Java
final RemoteServerBuilder bld = RemoteServerBuilder.create(hostName, port);
```
You put the host name and port you want to publish the service in the create method of the builder. Now the builder was created.
***
After you create the builder you can add a lot of services and clients. The server contains only a _control service_ that is opened. You need always an own implementation for this service. This is the only exption at the system does not create a proxy cause the logic is absolutly server specific. See how to create a control service. You can add the implementation here:
```Java 
bld.withControlService(myControlImpl);
bld.withControlService(myImpl1, myImpl2, ...)
```
You can add only one implementation or add a lot of it.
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
Optional you can add a model data object. This is an implementation of a client side used _Remote Model_ 