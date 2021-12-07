Asynchronous events are defined in an `async_events.xml`. This is similar to defining regular events with `events.xml`. An asynchronous event can have many subscribers which listen to it and get notified when the event is dispatched.

### Example Async Event
```xml
    <async_event name="sales.order.created">
        <service class="Magento\Sales\Api\OrderRepositoryInterface" method="get"/>
    </async_event>
```
The above code defines an `async_event` named `sales.order.created` and when it is dispatched to its subscribers it will have the payload which is the return value of `Magento\Sales\Api\OrderRepositoryInterface::get`