### Classes
First we nneed an interface to create the base for the _Event Service_. We need the following annotations:
* ``RemoteEventService`` (Mark an interface as _Event Service_)
* ``Event`` (Mark a method in an interface as _Event Method_)

```Java
@RemoteEventService
public interface MyEventService {
  @Event(eventClass = MyEventReceiver.class, event = "alert")
  void fireAlert(int level);
  ...
}
```
As target event class and target event you link to the _Event Receiver_ within the event listener to call on client side.

### Integration
You can add this service as a service on client side and as a client proxy on server side to call events on all connected clients:
```Java
//Server Side
bld.withEventClient(MyEventService.class);
```
```Java
//Client Side
bld.withRemoteEventService(MyEventService.class);
```
You add it with the builder.

### Usage
The event service is only usable from server side. On Client side you can do nothing cause the logic is implemented in proxies.
```Java
svr.getBroadcast().getEventClient(MyEventService.class).fireAlert(10);
```