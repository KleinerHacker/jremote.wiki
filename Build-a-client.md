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
Now you can open the client:
```Java
try {
  clt.open();
} catch (IOException e) {
  ...
}
```
With this call the client starts the keep alive system to try to connect the server. If the server is reachable the client connect to server immediately. After this the client ping the server frequenty and check that the client is known. If the connection is lost the client try to reconnect to server until client was closed or service is reachable. The connection state changes are observable via state listener on client.
***
Now we can interact with all client methods. We start with _Remote Model_ and _Observer_ proxies:
```Java
final MyModel myModel = clt.getData().getRemotePushModel(MyModel.class);
myModel.get...
```
```Java
final MyObserver myObserver = clt.getData().getRemotePushObserver(MyObserver.class);
myObserver.add...
```
We can access the _Remote Model_ to get initial pushed data and get data if a change was observed. In the _Observer_ we store our listener which are called if the _Remote Model_ was changed by a server side push.
***
Also we can get the _Event Receiver_ to listen on server side event calls:
```Java
final MyReceiver myReceiver = clt.getData().getRemoteEventReceiver(MyReceiver.class);
myReceiver.add...
```
Here we store all listener which are called in case of a server side event call.
***
Too, we can get a control service to call methods on server to interact with server:
```Java
final MyController myController = clt.getControl().getControlClient(MyController.class);
... = myController.doAny(...);
```
It returns a proxy client to call method on server. A control function has any signature.
***
At the end you close the ``RemoteClient``:
```Java
try {
  clt.close();
} catch(EWxception e) {
  ...
}
```
The keep alive system is stopped, client is unregister from server and pull down its services.