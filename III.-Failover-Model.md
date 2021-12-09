Sometimes an asynchronous event might not be handled successfully. In such events, we would like to retry for a certain number of times before considering the message a dead letter.

This module has a retry mechanism that fires automatically in case a notifier did not successfully notify a recipient.

![image](https://user-images.githubusercontent.com/40108018/145378601-9aa71699-c427-4983-aa5e-18455703101a.png)

A notification is retried with exponential back off [[1]](#notes).


***
#### Notes
1. Requires RabbitMQ queues since RabbitMQ has native support for delaying message delivery and automatic dead letters.  