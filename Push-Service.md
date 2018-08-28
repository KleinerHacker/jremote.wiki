### Classes
To create a push service we start with an interface. We need the following annotations in this step:
* ``RemotePushService`` (Mark an interface as _Push Service_)
* ``Push`` (Mark a method as _Push Method_)
```Java
@RemotePushService
public interface MyPushService {
  @Push(modelClass = MyModel.class, property = "name")
  void pushName(String name);
  ...
}
```
The concrete push method need the ``Push`` annotation with parameters ``modelClass`` (setup the target _Remote Model_ on client side) and ``property`` (setup the target _Model Property_ in given _Remote Model_ interface). The pushed data will stored in the client _Remote Model_ on given property. Additional the _Remote Observer_ (if exists) is called, too.

There are a special handling for collections and arrays: You need to define that the target is a collection or an array. There are two ways to do this:
```Java
@Push(modelClass = MyModel.class, property = "list")
void pushList(List<String> lst);
```
This push method replace the complete content of the given _Model Property_ list and call _Remote Observer_, if exists.
```Java
@Push(modelClass = MyModel.class, property = "list", type = PushMethodType.SingleListItem)
void pushListUpdate(String value, PushItemUpdate update);
```
With this method you update only one item in the list. The first parameter must be the concrete value, the second parameter must be the update mode, always of type ``PushItemUpdate``. It allows to say system, how to update value:
* ``Add`` (Item will added to list)
* ``Remove`` (Item will removed from list)
* ``Update`` (Item is updated in list, __only usable for complex types, not for natives / Strings__)

Please note that you should always implement ``equals`` and ``hashcode`` for used objects.

### Integration
This interface can be added as _Push Service_ at client side and as _Push Client_ at server side via its builder:
```Java
//Server Side
bld.withPushClient(MyPushService.class);
```
```Java
//Client Side
bld.withRemotePushService(MyPushService.class);
```
If the server is opened you can get the proxy client.
### Usage
On client side you cannot do anything with this cause the system creates a proxy with all needed logic. On server side you can get a client proxy to push to all clients:
```Java
svr.getBroadcast().getPushClient(MyPushService.class).pushName("Alvine");
```
