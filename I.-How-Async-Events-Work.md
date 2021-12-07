Asynchronous events are defined in an `async_events.xml`. This is similar to defining regular events with `events.xml`. An asynchronous event can have many subscribers which listen to it and get notified when the event is dispatched.

![How It Works](https://user-images.githubusercontent.com/40108018/144949919-4639598e-1de4-4806-b662-60281468e81c.png)


### Example Async Event
```xml
    <async_event name="sales.order.created">
        <service class="Magento\Sales\Api\OrderRepositoryInterface" method="get"/>
    </async_event>
```
The above code defines an `async_event` named `sales.order.created` and when it is dispatched to its subscribers it will have the payload which is the return value of `Magento\Sales\Api\OrderRepositoryInterface::get`