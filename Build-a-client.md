To create a client use the ``RemoteClientBuilder``. In first step create the builder:
```Java
final RemoteClientBuilder bld = RemoteClientBuilder.create(targetHost, targetPort, ownPort);
```
You see we need the server host name and port, and we need an own port to say where the client services are hosted.
***
With the created builder you can add push and event services. This services are hosted by the client under its own port. The information about the client are send in registration step, called automatically in ``open()`` method of client.
```Java
bld.withRemotePushService(MyPushService.class, ...);
bld.withRemoteEventService(MyEventService.class, ...);
```
You can see we can add multple services with one method call. The services are published from a generated proxy.
***
Additional you can add a _Remote Model_ and a _Observer_ to store values from server side push and listen on push value changes:
```Java
bld.withRemotePushModel(MyModel.class, ...);
bld.withRemotePushObserver(MyObserver.class, ...);
```
You can see we can add multple services with one method call, too. The classes are used to generate a usable proxy. More see below.
***
Additional you can add an _Event Receiver_ to listen on server side event calls:
```Java
bld.withRemoteEventReceiver(MyReceiver.class, ...);
```
You can see we can add multple services with one method call, too. The classes are used to create usable proxies, see below.
***
You can now add _Control Services_ for controlling the server via a client proxy. It creates a proxy to call server:
```Java
bld.withRemoteControlClient(MyController.class, ...);
```
You can see we can add multple services with one method call, too.
***
At the end you create the ``RemoteClient`` with call of ``build()`` method:
```Java
final RemoteClient clt = bld.build();
```
Now the ``RemoteClient`` is created and ready to interact.
***