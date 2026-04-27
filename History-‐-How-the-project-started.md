Hubcon started as simple controllers (Hub Controller -> Hubcon) for SignalR. I hated having to register every message manually,
so I made a custom abstract Hub class, which meant controllers for both server and client.
Both would implement controllers and their contracts.

It worked, I was happy with 1700 RPS at that time. but it was limited in development experience, inefficient, not very flexible and had too many abstractions.

I left the project for some time, been in jobs, and I got really frustrated with the repetitive integration work.
I thought that this should already be automated, and I got enough motivation to start this journey.

I first dived into the world of subscriptions and I found GraphQL through HotChocolate, I wanted to use it as a
transport layer for hubcon by avoiding the model binding and validation for performance, and it worked great, until I saw
how limiting it was for clients and general capabilities. Not to mention how hard it was to simply configure a little, **just a little** 
more custom solution. Not to mention it **always broke** the IObservable<T> objects it generated for subscriptions on the
client side, making everything **harder to implement and maintain**.

So, I dived into making my own websocket messaging protocol.

Implemented a subscription system that doesn't break when the connection is lost, easier to work with, more flexible, easier to understand, and most importantly, **way faster**.

If the connection is lost, it just waits for the reconnection and re-subscribes, and everything works as always.

Unfortunately, I removed that feature due to security concerns but:

Implemented an ingest system. Servers can receive one or multiple IAsyncEnumerable<T>'s from the client and consume them concurrently.

Implemented a faster method calling system, through HTTP or Websockets, as you wish.

Implemented a lightweight custom middleware pipeline with extended details about the operation, the crafted request and circuit break support.

Implemented extensive configuration options to change the framework behavior, with a lot of granularity.

Implemented hooks, rate limiters, authentication, and authorization, and everything with very high performance and minimal memory footprint in mind.

Why? Because I hate manual integrations and repetitive work.
