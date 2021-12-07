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
