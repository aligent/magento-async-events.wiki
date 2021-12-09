# Introduction

Async Events allows you to define and process events asynchronously. A common use case for this is to create webhooks (publishers) or relaying information into another system in real time.

## Requirements
1. Magento `>= 2.3.6`
2. PHP `>= 7.0`
3. RabbitMQ (Recommended) [otherwise see configuring to use DB](https://github.com/aligent/magento-async-events/wiki/Using-DB-Queues)

## Getting Started
It is recommended that you install this module via composer. It is not published on packigist yet, therefore you will have to include the url of this git repository in your `composer.json`

```jsonc
{
  // ...
  "repositories": [
    {
      "type": "vcs",
      "url": "git@github.com:aligent/magento-async-events.git"
    }
  ]
}
```

Then run
`composer require aligent/async-events` to require it as a dependency via composer

**If you are using RabbitMQ, you need to make sure that a config for `amqp` is present in your `env.php`**

Enable the module with
1. `bin/magento module:enable Aligent_AsyncEvents`
2. `bin/magento setup:upgrade`

## `NotifierFactory` Setup
A factory by default is not setup, however reference implementations are provided. A simple factory and a HTTP notifier is provided as a reference. To use it include the following in a `di.xml`  

```xml
<preference for="Aligent\AsyncEvents\Service\AsyncEvent\NotifierFactoryInterface"
            type="Aligent\AsyncEvents\Service\AsyncEvent\NotifierFactory" />

<type name="Aligent\AsyncEvents\Service\AsyncEvent\NotifierFactory">
    <arguments>
        <argument name="notifierClasses" xsi:type="array">
            <item name="http" xsi:type="object">Aligent\AsyncEvent\Service\AsyncEvent\HttpNotifier</item>
        </argument>
    </arguments>
</type>
```

Note that in this setup, the `name` of the notifier (`http` in this case) is what you'll be using to say which notifier a subscription should use. if you had multiple different notifiers, you have to configure them here.

## Consumers

The `event.trigger.consumer` and the `event.retry.consumer` should be running in order to pick events from the queue and process them.

i.e:
```bash
$ bin/magento queue:consumer:start event.trigger.consumer
$ bin/magento queue:consumer:start event.retry.consumer
```