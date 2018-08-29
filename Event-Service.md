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
### Usage