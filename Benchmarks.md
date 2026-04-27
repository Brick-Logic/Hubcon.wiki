Here we will cover the performance and stability points of the framework.

## 📊 Performance

### Hardware used for testing

One Desktop PC:
- Ryzen 5 5600X
- 48GB DDR4 RAM
- 512gb NvmE SSD
- Windows 10

One HP Proliant ML350p G8 server:
- Xeon E5 2660 V1
- 96gb DDR3 RAM
- 5.4tb in raid 5 configuration
- Proxmox 7.4 VE running a windows server 2022 datancenter VM

This information will be very relevant later.

### How were the metrics collected?

To measure the requests per second, we use a custom integrated lightweight telemetry middleware on the server that uses low-level counters to get maximum precision, without affecting the pipeline latency. Then, we print the result every 1 second to the console title through an event from ITelemetryService.

The client was single-threaded, limited to Core 0, while the server was allowed to use all 6 cores/12 threads.

The target request count is 500 million in this case, with *multiple active middlewares* detailed later.

These are the observed requests per second on the Ryzen 5 PC:

| Operation Type                      |   Requests per second   | Client CPU Usage | Server CPU Usage | Client RAM Usage | Server RAM Usage |
|-------------------------------------|-------------------------|------------------|------------------|------------------|------------------|
| HTTP round-trip 48 threads          |         ~60.000         |       ~10%       |       ~45%       |       35 MB      |       37 MB      |
| HTTP one-way call 48 threads        |         ~72.000         |       ~10%       |       ~50%       |       35 MB      |       37 MB      |
| WebSocket Event Streaming           |         ~500.000        |       ~10%       |       ~43%       |       35 MB      |       38 MB      |
| WebSocket Round-Trip 256 threads    |         ~85.000         |       ~10%       |       ~23%       |       35 MB      |       38 MB      |
| WebSocket One-Way Call 256 threads  |         ~110.000        |       ~10%       |       ~27%       |       35 MB      |       38 MB      |
| WebSocket Ingest 256 threads        |         ~110.000        |       ~10%       |       ~28%       |       42 MB      |       39 MB      |
| WebSocket Event Streaming           |         ~600.000        |       ~10%       |       ~33%       |       40 MB      |       37 MB      |

Some notes:
- These tests were conducted in the same physical PC, therefore shared CPU. Results can vary between hardware configurations and operating systems.
- 256 concurrent requests in the client sharing the same connection. Keeps stable even at 65k parallelism level at the cost of
  latency.
- WebSocket concurrent requests share a single connection by design.
- HTTP uses less threads due to HTTP protocol being more heavy, though that only applies to client.

The tests included the following active middlewares and mechanisms on the server:
- WebSocket middleware with rate limitiming at 3 granularity levels.
- A global exception middleware.
- Telemetry middleware to accurately read speeds.
- Concurrency limiter middleware. 
- Authorization middleware + JWT handler with 1 role.
- Routing middleware.
- Data annotation validations before endpoint execution.

The tests also included the following mechanisms on the client:
- Interceptors/Hooks on 3 granularity levels.
- Remote cancellation coordination and token propagation.

### WebSocket connected clients test
For this test, i disabled the internal client cache to allow any number of parallel connections.

In local tests, i managed to connect up to 30k clients before the OS runs out of sockets. 

This is where the HP Proliant server comes to play and lets me reach 40k clients with just 1.8 to 2.1 ram usage and 66% of CPU.

Due to socket assignment limitations on Windows, I'm unable to test more client counts for now, but it should theoretically support up to 100k concurrent clients and more at the cost of latency.

The architecture is stable with high client counts, I will be making a better testing environment for this, but I'm confident it can handle much more if a modern CPU is used.