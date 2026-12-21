# CICD2 Lab 7 — RabbitMQ Fundamentals

## Try it yourself — `delivery_method`

The order model now includes `delivery_method` (for example `delivery` or `collection`). FastAPI publishes it in the queued JSON body, and the worker prints it with the order details, for example:

`Processed: 2 x Phone (delivery)`

## Observations

### What is the difference between a producer, a queue and a consumer?

The **producer** (FastAPI) creates and publishes messages. The **queue** (`orders_queue` in RabbitMQ) stores those messages until they are delivered. The **consumer** (`worker.py`) receives messages from the queue, processes them, and acknowledges them.

### When the worker was stopped, why did the Ready count increase?

With no consumer connected, published messages stay in the queue waiting for delivery. Each new order therefore increases the Ready count because nothing is taking messages out of the queue.

### What changed in RabbitMQ Management while the worker was processing a message?

Consumers became 1. One message moved from Ready to Unacknowledged while the worker slept for 12 seconds. After the worker finished and ACKed, Unacknowledged returned to 0 and Ready decreased.

### What does HTTP 202 Accepted tell the client, and what does it not guarantee?

HTTP 202 means the request was accepted for later processing and the order was queued. It does not guarantee that a worker has processed the order, completed payment, updated a database, or finished any business logic.

### Why is `await` useful when a FastAPI endpoint communicates with RabbitMQ?

Connecting to RabbitMQ and publishing a message are network I/O. `await` pauses that request without blocking the event-loop thread, so Uvicorn can keep handling other requests while waiting for RabbitMQ to respond.

### What changed when you set `prefetch_count=2`? Did the worker actually process two orders at the same time?

RabbitMQ could deliver up to two unacknowledged messages to the worker, so Unacknowledged could reach 2. The worker did **not** process two orders concurrently: the `async for` loop still handled messages one after another.

### With two consumers using `prefetch_count=1`, what did the Consumers and Unacknowledged counts show?

Consumers showed 2. Unacknowledged could reach 2 because each worker may hold one unacknowledged message at a time. RabbitMQ distributed delivery attempts between the two competing workers.

### What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?

When Worker A was stopped mid-processing, its unacknowledged message was requeued and could be delivered again to Worker B. RabbitMQ tracks delivery and acknowledgements, not whether the business work already happened, so a retried message must be safe to handle again (idempotent).

### In your own words, what does an event loop do while an async function is awaiting a network operation?

While a coroutine is waiting on network I/O, the event loop can run other ready work. When the network result arrives, the loop resumes the paused coroutine. That gives concurrency during waiting without dedicating a thread to every request.

# CICD2 Lab 8 — Fanout and topic routing

![Fanout queues](docs/lab8-fanout-queues.png)

`lab8.notify` and `lab8.analytics` are both bound to the fanout exchange `lab8.order_events`. Each has its own Ready message.

![Topic bindings](docs/lab8-topic-bindings.png)

`lab8.topic_events` is a topic exchange. `lab8.orders` is bound with `order.*`, `lab8.payments` with `payment.#`, and `lab8.audit` with both `order.#` and `payment.#`.

### What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange?

Two consumers on one queue compete, so each message is delivered to only one of them. Two queues bound to a fanout exchange each get their own copy. Both `lab8.notify` and `lab8.analytics` received order 202.

### When Analytics was stopped, what happened to its Ready count and to Notification processing?

Analytics Ready rose to 1 for order 203 and stayed there until that listener was restarted. Notification still received and acknowledged the same event immediately.

### What is the difference between `order.*` and `order.#`? Give an example that matches one but not the other.

`order.*` matches exactly one word after `order`. `order.#` matches zero or more words. `order.created` matches both; `order.created.online` matches `order.#` but not `order.*`, so it reached `lab8.audit` and not `lab8.orders`.

### Why did the `event_listener.py` program work for different queues without new Python code?

It takes the queue name as a command-line argument and only prints the routing key and body. The broker bindings decide which events are placed in that queue.

### What is a poison message, and why does dead lettering require a configured route?

A poison message is one a consumer keeps failing to process, such as malformed JSON. RabbitMQ does not detect that on its own. A message is dead-lettered only when the queue has a dead-letter exchange configured and the consumer rejects it without requeue, or another configured reason such as TTL applies. The message on `lab8.expiring` moved to `lab8.dead` after 5 seconds because `x-dead-letter-exchange` was set to `lab8.dlx`.
