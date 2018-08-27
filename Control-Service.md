### Classes
First we need an interface with expected annotations:
* ``RemoteControlService`` - Mark an interface as a _Control Service_
* ``Control`` - Mark a method as _Control Method_

So we need an interface with this annotations:
```Java
@RemoteControlService
public interface MyController {
  @Control
  int sum(int x, int y);
  ...
}
```
You see a simple interface and... thats all we need. The rest will be implemented by proxies, with exception of the concrete logic implementation on server side:
```Java
public class MyControllerImpl implements MyController {
  @Override
  public int sum(int x, int y) {
    return x+y;
  }
  ...
}
```
This implementation shows the logic of controller.
### Integration
Now we integrate the classes. On server side, we add it to ``RemoteServerBuilder``:
```Java
bld.withRemoteControlService(MyControllerImpl.class);
```
On client side we need only the interface to create a proxy client to call server (``RemoteClientBuilder``):
```Java
bld.withRemoteControlClient(MyController.class);
```
### Usage
At runtime we can access the client proxy via ``RemoteClient`` to call directly on server:
```Java
final int result = clt.getControl().getControlClient(MyController.class).sum(10, 20);
```
We get now '30'.