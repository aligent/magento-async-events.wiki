Asynchronous events are defined in an `async_events.xml`. This is similar to defining regular events with `events.xml`. An asynchronous event can have many subscribers which listen to it and get notified when the event is dispatched.



![How It Works](https://user-images.githubusercontent.com/40108018/144950864-3c60dd5b-4146-45b7-904d-5c6d25d2a1fd.png)


The above image describes the logical flow of a single asynchronous event dispatched to three subscribers. The event is dispatched from Magento and placed on a queue. Then it is picked up by a consumer that is responsible to dispatch the notifications to the subscribers in a way intended for them.

For example, subscriber 1 and 2 might need want to be notified using REST and subscriber 3 might want to use gRPC.


### Example Async Event
```xml
    <async_event name="sales.order.created">
        <service class="Magento\Sales\Api\OrderRepositoryInterface" method="get"/>
    </async_event>
```
The above code defines an `async_event` named `sales.order.created` and when it is dispatched to its subscribers it will have the payload which is the return value of `Magento\Sales\Api\OrderRepositoryInterface::get`