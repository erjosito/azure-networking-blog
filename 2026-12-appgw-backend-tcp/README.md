# What Application Gateway does with backend TCP connections

**Date:** 2026-12-16  
**Status:** Published.  
**Scope:** Measured behavior of Azure Application Gateway Standard_v2 HTTP/1.1 Layer 7 proxying in one Sweden Central deployment. Not a service guarantee.

> These are packet-level observations from one deployment, not contractual port limits or platform timer guarantees. The private baseline and public-backend extension use the same synthetic HTTP server.

## Results at a glance

| Question | Observed result |
|---|---|
| Connections reused? | **Yes**, for public and private backends. Default mode shares pooled connections; dedicated mode reuses the connection associated with each frontend connection. |
| Backend TCP idle timeout? | **Approximately 60s** with default pooling. Dedicated idle followed the HTTP timeout in the intervention: **20s to 40s**. |
| TCP keepalives? | **None observed** before idle closure. Zero-window probes during backpressure were a different mechanism. |
| Source IP at backend? | Public backend: **gateway frontend public IP**. Private backend: **instance private IP**. |
| SNAT ports per instance, public backend? | **1,024 observed** for one destination IP:port. Held connections roughly doubled from **2,000 to 4,000** when scaling from two to four instances. |
| TCP connection-establishment timeout? | **Approximately 60s** when SYNs were dropped, despite HTTP timeout 20s. |
| Port-release delay after FIN/RST/SYN timeout? | Reuse timing varied; **exact platform release timers remain unproven**. |

Application Gateway reuses backend TCP connections. Microsoft documents that much. The harder questions start immediately afterward: how long does an unused connection survive, does the gateway send TCP keepalives, and what happens when the connection is still in the pool but no longer works?

I built a small lab to follow the packets rather than infer the answers from HTTP status codes.

The first result was **about 60 seconds for an idle default-pooled backend connection**, for both public and private backends. Dedicated connections behaved differently: changing one setting's HTTP request timeout from 20 to 40 seconds moved its idle closure from about 20 to **40 seconds**, while matched controls stayed unchanged.

Public backends introduced another limit: observed **1,024-port source blocks per gateway instance**. Two instances held about 2,000 connections to one public destination; four held about 4,000. A matched private destination exceeded 6,800 with two instances. Those observations support the SNAT explanation in this lab, not a universal concurrency guarantee.

A separate experiment found a **60-second connection-establishment deadline** when backend SYNs disappeared. That is not the same observation as default-pool idle retirement.

The more interesting finding was a trap: packets Wireshark labelled as keepalives appeared during backpressure, but their surrounding TCP window and sequence numbers identified **zero-window persist probing**, not periodic probes of an otherwise idle connection.

## What the documentation answers, and what it does not

The [backend settings documentation](https://learn.microsoft.com/en-us/azure/application-gateway/configuration-http-settings#dedicated-backend-connection) explicitly says Application Gateway reuses idle backend connections by default. It also describes **Dedicated Backend Connection**, which provides a one-to-one mapping between frontend and backend connections.

The [FAQ timeout section](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-faq#what-are-the-settings-for-keep-alive-timeout-and-tcp-idle-timeout) discusses client-facing keep-alive and frontend IP timeouts. Those values do not, by themselves, establish the lifetime of a connection in the backend HTTP pool.

There is another easy misreading. The FAQ includes an answer saying backend connections do not use keepalive, but that answer sits under **Configuration - TLS/TCP proxy**, the Layer 4 feature. It is not a reason to conclude that the Layer 7 HTTP proxy opens a new backend TCP connection for every request.

I did not find an explicit Layer 7 backend pooled-idle timeout or a guaranteed TCP keepalive cadence in those pages. That is the gap this experiment addresses.

## A backend that makes connection identity visible

The initial lab used one Standard_v2 gateway and one Ubuntu VM. Two independent backend processes bound to different private IP addresses on that VM. Each had a separate health-probe endpoint, so health checks did not keep the measured application connections busy.

Three gateway listeners provided controlled comparisons:

| Listener | Backend targets | Connection mode |
|---|---|---|
| Solo | A | Default pooling |
| Pair | A and B | Default pooling |
| Dedicated | A | Dedicated backend connections |

The synthetic HTTP/1.1 backend returned its connection ID and request count, logged the peer address and port, consumed complete request bodies, and used explicit response lengths. Its idle read timeout was one hour. Server-side `SO_KEEPALIVE` was explicitly disabled.

A test client ran on the same VM but reached the gateway through its public frontend. A NAT Gateway supplied that client egress; it was **not in the measured gateway-to-backend path**.

At the backend NIC, tcpdump captured traffic from the gateway subnet. Client operation IDs, socket logs, and a SQLite execution ledger made it possible to connect three different observations:

- What the client received.
- What happened on the backend TCP stream.
- Whether the backend actually executed the synthetic operation.

Two processes on one VM are useful for controlled target selection. They do not prove resilience to a VM or zone failure.

The extension added a second Ubuntu VM with two private addresses, each associated with its own public IP. Separate listeners targeted the same application through its public or private address, in default or dedicated mode. An alternate application port and a second public destination provided controls during pressure tests. The original private listeners stayed available throughout.

The client still used NAT Gateway for frontend access. That NAT Gateway was not on the gateway-to-public-backend path either; the public backend's packet capture showed the gateway frontend public IP, not the client's egress IP.

## Different timers, not one

| Experiment | Observation |
|---|---|
| Leave a pooled backend connection unused | Gateway-initiated FIN at approximately 60 seconds |
| Leave a dedicated backend connection unused | Approximately 20 seconds with HTTP timeout 20; changing only one setting to 40 moved that path's idle FIN to approximately 40 seconds |
| Silently drop SYNs for a new backend connection | HTTP 504 after 60.004 seconds |
| Accept the request but send no response headers for 25 seconds | HTTP 504 after 20.005 seconds, with a 20-second backend request timeout configured |

The backend pool's idle lifetime, establishment deadline, and response-wait timeout need to be diagnosed separately.

### Dedicated idle: a controlled 20-to-40-second intervention

During pressure tests, five-second application heartbeats kept dedicated connections active, and backend connection IDs verified that the held connections remained unchanged.

To investigate dedicated idle retirement, I changed only the public dedicated setting's HTTP `requestTimeout` from 20 to 40 seconds. I seeded four idle connections and captured their closure:

| Backend path | Configured HTTP timeout | Last response to backend EOF | First FIN |
|---|---|---|---|
| Public, default pooling | 20s | 60.000s | Gateway |
| Public, dedicated | 40s | 40.001s | Gateway |
| Private, default pooling | 20s | 60.000s | Gateway |
| Private, dedicated | 20s | 20.002s | Gateway |

There were no packets after the first idle second and before FIN on any of those four streams. Capture accounting was 134 captured, 134 received, zero dropped. I restored the public dedicated setting to 20 afterward.

That intervention supports a relationship between the HTTP timeout and dedicated backend idle retirement in this deployment. It does not show that the default pool follows that setting, nor does it turn this undocumented observation into a service guarantee.

### Idle pooled connections: approximately 60 seconds

I first proved reuse: several distinct requests travelled over the same established backend TCP stream, without another SYN handshake.

Then I stopped application traffic. A seeded connection served 12 requests before the idle observation. Application Gateway initiated closure about **60.001 seconds after the last completed response**. The backend's own one-hour timeout had not expired.

The concurrency experiment provided a useful second sample: **19 observed connection closures fell between 60.000 and 60.004 seconds after their last completed response**.

This is stronger evidence than observing a new SYN after a pause. A gateway can select a different connection while an older connection remains open. To establish expiry, I needed the old stream's closure and its direction.

It remains an observed implementation behavior for this configuration, not a promised service-wide value. I did not identify a documented customer setting for changing this Layer 7 backend pooled-idle timer.

### New connections: another 60-second observation

For the establishment test, I dropped only SYN packets from the gateway subnet to backend A's application port. The separate health endpoint stayed available.

A fresh connection through the dedicated listener could not complete its handshake. With the client willing to wait 140 seconds, the gateway returned **504 at 60.004 seconds**. Successful requests before and after the fault verified the baseline.

The capture showed repeated SYNs while no SYN-ACK reached the gateway. This was not a request waiting 60 seconds for an application response: the backend application connection had never been established.

The identical rounded value does not reveal the gateway's internal parameter names or prove that this and pool retirement use a shared knob.

### Response progress: a 20-second timeout is not necessarily a 20-second transfer limit

The HTTP backend setting used a 20-second request timeout.

A five-second delay before response headers succeeded. A 25-second delay returned 504 after 20.005 seconds. However, a response sending six 1-KiB chunks at six-second intervals completed successfully in approximately **30 seconds**.

In this test, continued response progress allowed a transfer to outlive the configured value. It would be a mistake to treat the setting as an unconditional wall-clock cap on every complete response. This sample does not establish every reset condition or behavior for every streaming protocol.

## Keepalives, or zero-window probes?

No TCP keepalive probes were observed on the idle pooled connections before their roughly 60-second closure. That does not prove that no internal keepalive setting exists; an idle connection could be retired before a longer keepalive timer ever fires.

During the upload backpressure test, however, Wireshark's `tcp.analysis.keep_alive` filter did return packets from Application Gateway.

The backend deliberately stopped reading an 8-MiB request for eight seconds. Its receive window reached zero. The relevant exchange was:

```text
Backend -> gateway: ACK=N, advertised receive window=0
Gateway -> backend: zero-payload ACK, SEQ=N-1
Backend -> gateway: ACK=N, advertised receive window=0
```

The gateway sent five probes while the receiver's window remained closed. Their intervals increased: approximately **0.432, 0.864, 1.728, and 3.584 seconds** between successive probes.

These are consistent with the sender's TCP persist behavior while data is outstanding and the receiver advertises no space. They are not evidence of an idle keepalive cadence.

**A Wireshark analysis label is a starting point, not the conclusion.** Check the receiver's last advertised window, sequence numbers, pending data, and timing.

Both the paused 8-MiB upload and an 8-MiB download whose client paused reading for eight seconds completed successfully. That is not a measurement of the gateway's buffering limit, and it does not prove unlimited tolerance of slow readers.

## Pooling crosses frontend connections; dedicated mode changes that

In a small mapping comparison, six requests each used a fresh frontend connection. A seventh frontend connection then carried six sequential requests.

That produced 12 requests over seven frontend connections in each mode:

| Mode | Frontend TCP connections | Observed backend TCP connections |
|---|---|---|
| Default pooling | 7 | 2 |
| Dedicated backend connections | 7 | 7 |

With default pooling, different frontend connections shared backend connections. With dedicated mode, each fresh frontend connection received a different backend connection; the persistent frontend connection reused its own backend connection for all six requests.

Dedicated mode therefore does **not** mean a new backend TCP connection per HTTP request. The unit of association is the frontend connection.

The matched public/private comparison reproduced the same mapping: 12 requests over seven frontend sockets used two backend sockets in default mode, versus seven in dedicated mode, for both destination types.

The bounded concurrency run also completed all 48 requests successfully, including load steps up to 16 clients. It observed 20 backend connections, but that is not a pool-size limit or a performance benchmark.

## Public backends: where the source address and port budget change

Microsoft [documents the source-address distinction](https://learn.microsoft.com/en-us/azure/application-gateway/how-application-gateway-works): connections to public backends use the gateway frontend public IP; private backends see a gateway instance's private IP. Both appeared in the captures exactly that way.

The relevant question is therefore not just how many HTTP requests the gateway can serve. It is how many concurrent backend connections need distinct translated tuples for one destination IP and port.

I used dedicated mode to make that demand explicit, kept established connections busy, and increased the number of frontend connections. A successful response did not count as a stable held connection unless its backend connection ID continued to match.

| Backend destination | Gateway instances observed | Unchanged held backend connections |
|---|---|---|
| Public IP, one destination IP:port | 2 | 1,973 |
| Public IP, same destination IP:port | 4 | 4,016 |
| Private IP on the same backend VM | 2 | 6,818 |

The four-instance snapshot broke down as 1,015, 980, 1,024 and 997 connections. One instance occupied its full observed 1,024-port block. Later two-instance recycling runs held 2,034 and 2,042 connections, reinforcing the approximately 2,048 aggregate observation without requiring every load distribution to fill both workers perfectly.

Different public destination IP, different destination port, and private-backend controls continued to succeed during pressure on the original public destination.

This is evidence consistent with a per-instance, per-destination SNAT constraint, not proof that every Standard_v2 deployment has a contractual 1,024-connection maximum. The private run's eventual plateau also remains unexplained; 6,818 is an achieved count, not the private-backend limit.

### How I attributed public SNAT ports to individual instances

All public connections had the same source IP at the backend, so packet capture alone could not identify the gateway worker.

The backend logged the translated source port and the `x-appgw-trace-id` header. I joined that header to `AGWAccessLogs.TransactionId`, obtaining `InstanceId` for each request and its backend connection. All held snapshot connections joined successfully in the accepted capacity runs.

Two workers, for example, used public source-port ranges 1,024-2,047 and 3,072-4,095: 1,024 distinct ports each over that run. Instance identities and blocks changed after scaling, so I did not assume that `appgw_1` always owned a particular range.

There is an important monitoring limitation. The [AppGW monitoring reference](https://learn.microsoft.com/en-us/azure/application-gateway/monitor-application-gateway-reference) does not list used or allocated SNAT-port metrics equivalent to Load Balancer's. `BackendConnectTime` and failed-request metrics can reveal symptoms, not occupancy.

Access logs contain `UpstreamSourcePort`, but that value differed from the translated public source port in this experiment. For private connections they matched. Counting the logged field alone would not have measured the public tuples observed at the backend.

### More instances, more frontends, or more destinations?

Scaling from two to four instances approximately doubled the held public connections. That was directly tested, with access logs confirming the actual serving instances, not merely the configured capacity.

I did not add multiple public IPv4 frontends. Application Gateway's [frontend limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#application-gateway-limits) are not the multi-public-IP SNAT configuration offered by Azure Load Balancer. More HTTP listeners, or adding a private frontend, does not by itself create another public IPv4 source address.

The alternate public IP and port controls establish that the pressured destination did not stop every backend connection. They do not measure an independent maximum for each other destination.

## Closing a connection is not the same as proving a port-release timer

For recycling, I held other connections open, retired approximately a quarter of the held cohort, and attempted replacements at recorded intervals. The packet analysis required a new SYN with a changed initial sequence number on the identical public source IP:port and destination IP:port.

| Teardown observed at backend | Later reused public tuples | First observed reuse after teardown |
|---|---|---|
| Gateway-first FIN subset in the initial FIN run | 4 | 5.594-7.868s |
| Backend-first FIN subset in the same run | 56 | 255.807-259.901s |
| Backend RST | 156 | 271.332-281.551s |
| Controlled dedicated-frontend close, gateway-first backend FIN | 440 | 6.044-280.513s; median 60.014s |

The FIN runs retired 508 tuples each; the RST run retired 510. Both FIN directions were present for every later-reused FIN stream. The four quick reuses in the initial run were gateway-first closures, not streams missing the reverse FIN.

Access-log correlation also ruled out an unchanged logged upstream tuple as the explanation for the quick initial FIN reuses. A controlled gateway-first follow-up then confirmed a much broader reuse distribution than the backend-first subset.

**These are observations of reuse, not exact release constants.** A port might become eligible between replacement attempts, and the allocator need not select it immediately. A SYN reaching the backend and a successful new backend accept were recorded separately; backend TCP state can affect the latter.

It would be misleading to turn the roughly 260-280-second observations into "Application Gateway always holds ports for four minutes after FIN or RST." The quick FIN cases alone refute that simple interpretation for the flows measured here.

### SYN drops: a 504 is not the start of a port-release stopwatch

The SYN experiment used an initial cohort of 3,072 requests, followed by eight cohorts of 64 at recorded offsets from the experiment start. Only SYNs from the gateway public source to an alternate application port were dropped; health probes stayed reachable.

All 3,584 requests returned 504, and the backend application accepted none. The capture contained exactly 2,048 distinct public source tuples, 1,808 of which carried more than one SYN initial sequence number.

Those second ISNs appeared 9.895-35.639 seconds after the corresponding first SYNs, while the initial request cohort was still pending. That establishes public tuple reuse for distinct TCP connection attempts, but does not map each attempt to an internal retry, client request or exact allocator expiration.

Consequently, the answer to "how long after a SYN timeout does the port become reusable?" remains **inconclusive as an exact platform timer**. The client-visible 504 is not a reliable timestamp for the end of each underlying TCP attempt or SNAT mapping.

## A stale pooled connection can cost a request

An idle timeout is only one reason a connection becomes unusable. A stateful device on the path can discard its flow state while both endpoints still believe the connection exists.

To model a blackholed established flow, I first identified a reused backend connection, then applied exact bidirectional drop rules for its TCP tuple. Health probes and other connections continued to work.

All four trials returned **504 after approximately 20 seconds**. Removing each rule restored normal traffic.

The operational lesson is not that Application Gateway never retries. It is that, in these trials, a successful health probe and the existence of other usable connections did not turn the affected request into a successful response.

## A failed HTTP response does not imply the backend did nothing

For the next test, the backend consumed the request body, committed an operation ID to its execution ledger, and closed with either FIN or RST before returning HTTP response headers.

For both GET and POST, those requests returned **502**, while the ledger recorded that each operation had executed once.

In the execution-ledger sample, 12 execution-bearing requests produced 12 ledger entries: four normal executions and eight executions followed by a response-path failure. No operation ID appeared twice.

That is useful evidence, but it does not establish exactly-once delivery or a universal no-retry policy. It shows the narrower and more important point: **a client receiving 502 cannot safely infer that its operation was not committed**.

The client needs an application-level strategy for ambiguous outcomes, such as idempotency keys and a way to query the operation's result. Blindly retrying a payment or provisioning action because a proxy returned an error is not a transaction protocol.

Explicit backend `Connection: close` responses were a different case: those responses completed successfully, after which the backend closed the connection.

## Health changes affect new selection without necessarily killing in-flight work

I made A's health endpoint return an unhealthy response while leaving its application process running. B remained healthy.

Some new requests still reached A during probe detection. Later sampled requests went only to B, and an API snapshot confirmed A unhealthy and B healthy. An already-running stream through the dedicated A listener completed successfully in about **28 seconds**, after A had become unhealthy.

After restoring A's health endpoint, it reappeared in subsequent request selection. All 46 requests in the combined health/mapping scenario succeeded.

That distinguishes health-based selection for new work from forcibly terminating every established connection. It is not a test of connection draining, deregistration, gateway maintenance, or backend VM loss.

## Measurement controls

Capture accounting required matching captured and received packet counts, with zero reported kernel drops. The large-transfer sample contained **2,974 packets** and the SYN-recycling sample **21,309 packets**, both meeting those checks. The 256-byte snapshots preserved TCP control information without retaining full transfer payloads.

## What I would take into a production investigation

Start by identifying the phase: idle pool retirement, TCP establishment, waiting for response progress, or an active transfer constrained by TCP flow control. A single phrase such as "the TCP timeout" hides too many different mechanisms.

Capture at the backend, give requests and connections distinct identifiers, and record application execution separately from response delivery. Keep probes out of the measured flow, check capture counters, and do not assume that a new SYN means the old connection expired.

For this deployment, the useful working model is:

**Default HTTP backend pooling with roughly 60-second idle retirement; different dedicated-idle behavior that followed the HTTP setting in a controlled intervention; a separate 60-second establishment deadline; public-backend SNAT consumption that scaled with instances; and application outcomes that cannot be inferred from proxy errors alone.**

Reuse stops when a connection closes or becomes unusable; the experiments covered idle gateway FIN, explicit backend closure, backend RST and stale blackholed flows. Closing a dedicated frontend also induced gateway-first backend closure. A new frontend connection did not, by itself, prevent default-pool reuse.

The backend-settings documentation also warns that returning an error or authentication challenge before consuming the complete request body can prevent dedicated connection reuse. Our backend consumed bodies, so that warning is documented guidance, not an additional behavior established by this lab. Health changes influenced new selection without necessarily killing in-flight work.

Those observations are a diagnostic baseline to reproduce, not a replacement for a documented service contract.

## Evidence and scope

The [source lab and report](https://github.com/erjosito/net-lab-builder/tree/main/labs/appgw-backend-tcp) include deployment code, the synthetic backend, experiment controllers and offline analysis. Readable summaries accompany compressed archives containing client traces, execution ledgers and packet captures. The [evidence manifest](https://github.com/erjosito/net-lab-builder/blob/main/labs/appgw-backend-tcp/show-output/publication-manifest.json) records file sizes, SHA256 hashes and archive membership; the lab report explains extraction.

Key private evidence directories are `idle`, `failures_corrected`, `faults`, `stalls`, `syn_deadline_confirmed`, `concurrency_corrected`, and `health`.

The public extension adds `public-compare`, `public-capacity2-corrected`, `private-capacity2`, `public-capacity4`, `dedicated-idle-timeout40`, `public-fin-recycle`, `public-rst-recycle`, `public-frontfin-recycle`, and `public-syn-recycle-corrected`. Machine-readable analysis summaries preserve counts, distributions and the distinction between observations and unresolved timer claims.

This post does not validate HTTPS backend behavior, HTTP/2 frontend behavior, WebSockets, Layer 4 proxying, independent-VM failover, gateway maintenance, exhaustive retry conditions, universal SNAT quotas, exact platform port-release timers, maximum pool size, or performance limits.

Final restoration verified gateway capacity two, HTTP timeout 20, all ten target/settings combinations healthy and all nine listeners returning 200. Test faults, load generators, captures and management tunnels were removed or stopped. This post reports completed experiments, not an instruction to retain or deploy the lab.
