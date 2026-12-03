# Private Link Direct Connect: overlapping spokes, but is it peering?

**Draft - not published.** Initial findings from a Spain Central lab on **3 December 2026**. Fixed-destination TCP publication is validated. PE-as-UDR-next-hop forwarding, VPN, reverse publications and the peering performance comparison are **not yet tested**.

Can two spokes use exactly the same address space, including the same client and private endpoint addresses, and still consume a hub application without peering? Yes: that control works in this lab.

The more interesting question is whether a route pointing at the private endpoint could replace the peering itself. That question remains open. A successful connection **to** a private endpoint is not a successful connection **through** it to an arbitrary original destination.

Here is what the packets and routes establish so far, and what they do not.

## What that feature flag actually enables

`Microsoft.Network/AllowPrivateLinkserviceUDR` enables **Private Link service Direct Connect**, currently in public preview. Unlike conventional Private Link service (PLS), which references a Standard Load Balancer frontend, Direct Connect publishes a **static privately routable destination IP** without that load balancer.

The [Direct Connect documentation](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect) describes UDR-related scenarios and on-premises publication. Neither the feature's name nor the phrase "direct IP-based routing" establishes that a private endpoint accepts arbitrary destination addresses as a virtual-appliance next hop.

Keep the two configurations separate:

```text
Validated control:
  client sends to 10.1.2.4:8080
  PE -> PLS -> configured destination 10.0.2.4:8080

Untested transit hypothesis:
  client sends to 10.0.2.5:8080
  UDR selects PE 10.1.2.4
  does the original destination survive?
```

In the second case, the UDR itself does not change the packet's destination.

## The intentionally repetitive address plan

Everything deployed for this first stage is in Spain Central, one of the preview's listed regions.

| Component | Hub | Spoke A | Spoke B |
|---|---|---|---|
| VNet | `10.0.0.0/16` | `10.1.0.0/16` | `10.1.0.0/16` |
| Application/client VM | `10.0.2.4` | `10.1.1.4` | `10.1.1.4` |
| Private endpoint | None in this stage | `10.1.2.4` | `10.1.2.4` |
| PLS NAT addresses | `10.0.1.4`, `10.0.1.5` | None | None |
| Private DNS answer | Not used by hub | `hub.lab.internal -> 10.1.2.4` | `hub.lab.internal -> 10.1.2.4` |

Both PEs reference the same hub PLS, whose `destinationIPAddress` remains `10.0.2.4`. There are **no peerings, load balancers, VPN gateways or application proxies** in this deployed topology. All three route tables are empty; the hub table is associated with the PLS subnet and the spoke tables with the client subnets.

The hub runs a synthetic HTTP echo on TCP 8080 and 9090. Replies contain the hostname, request ID, socket peer and local socket destination. The clients disable HTTP proxy use and open fresh connections.

The three Ubuntu VMs are `Standard_B2ts_v2`, with 1 GiB nominal memory. Azure NIC metadata reports accelerated networking disabled; guest `eth0` MTU is 1500. These are inexpensive functional probes, not a platform throughput testbed.

Each VM has a Standard public IP for explicit bootstrap/management egress. Workload NSGs deny unmatched inbound traffic, including public SSH and application access. Management uses Azure Run Command. **Every application probe targets private addresses.**

[VNet and subnet configuration](evidence/diagnostics/vnets.json), [NICs](evidence/diagnostics/nics.json), [NSGs](evidence/diagnostics/nsgs.json), [PLS](evidence/diagnostics/private-link-service.json) and [PE connections](evidence/diagnostics/private-endpoints.json) preserve the actual configuration.

## The control works, with a precise scope

The first readiness run completed **80/80 requests**: 20 per port from each spoke. The diagnostic pass later completed another **20/20**, five per port from each spoke. Every diagnostic response matched the hub hostname, request ID and requested backend port. Direct requests to `10.0.2.4:8080` timed out from both spokes.

Those are sequential spoke runs. They do **not** establish simultaneous identical-five-tuple behavior, connection scale or failure isolation.

One provider-side packet sample shows the translation clearly:

```text
10.0.1.5.4093 > 10.0.2.4.8080:
  GET /diagnostics?client=vm-plsov-spoke-a&port=8080&n=0 HTTP/1.1
10.0.2.4.8080 > 10.0.1.5.4093:
  HTTP/1.1 200 OK
```

The corresponding response identified peer `10.0.1.5:4093` and local destination `10.0.2.4:8080`. Spoke B's later response identified peer `10.0.1.5:2036` and the same local destination.

Both clients really originate from `10.1.1.4`, but the application sees a **PLS NAT address and translated source port**, not that overlapping client address. Replies target the hub's NAT prefix, which is locally reachable in the hub. No route back to a globally unique spoke prefix is needed for these established connections.

Do not assign a tenant identity to a NAT address: both consumers used `10.0.1.5` in the samples. Two configured NAT IPs do not imply one dedicated address per consumer. Client-supplied request labels are correlation aids, not authentication.

PROXY protocol is disabled here. General PLS documentation describes original-client information and a PE LinkID in PROXY v2, but that is not a tested Direct Connect attribution result in this article.

The [provider packet sample](evidence/diagnostics/guest-hub-finish.json) covers **spoke A only**. Spoke B has its [client packets and full responses](evidence/diagnostics/guest-spoke-b.json), plus the [provider application journal](evidence/diagnostics/guest-hub-closure.json). Capturing on Linux `any` also recorded some packets on both `eth0` and its subordinate device; those duplicate interface observations are not extra application requests.

## Linux and Azure can show very different routing stories

On a spoke, Linux reports the same immediate gateway for the PE and the real hub address:

```text
$ ip route get 10.1.2.4
10.1.2.4 via 10.1.1.1 dev eth0 src 10.1.1.4 uid 0

$ ip route get 10.0.2.4
10.0.2.4 via 10.1.1.1 dev eth0 src 10.1.1.4 uid 0
```

That says where the guest hands the packet to Azure. It does not describe the fabric's final routing decision.

The Azure VM NIC effective route tables add the missing distinction. These selected rows are identical in both spokes:

| Prefix | Source | State | Next hop |
|---|---|---|---|
| `10.1.2.4/32` | Default | Active | `InterfaceEndpoint` |
| `10.1.0.0/16` | Default | Active | `VnetLocal` |
| `10.0.0.0/8` | Default | Active | `None` |
| `0.0.0.0/0` | Default | Active | `Internet` |

The local PE has its host route. The real hub address instead matches the RFC1918 discard route. This is consistent with the successful PE connections and failed raw hub-IP control.

It also explains a trap in the proposed default-route design: adding only `0.0.0.0/0 -> PE` would not beat the more-specific `10.0.0.0/8 -> None` route for this hub. An explicit hub-prefix route is the right first experiment. Whether packets selected by that route can traverse the PE is a **separate, still-unmeasured property**.

The hub VM's effective routes include `10.0.0.0/16 -> VnetLocal`, covering the observed `10.0.1.5` reply destination. Do not mistake the hub **VM's** route table for visibility into the managed PLS NIC.

[Full spoke A routes](evidence/diagnostics/effective-routes-spoke-a.json), [spoke B routes](evidence/diagnostics/effective-routes-spoke-b.json), [hub routes](evidence/diagnostics/effective-routes-hub.json) and [route-table associations](evidence/diagnostics/route-tables.json) are included.

## Mtr sees the endpoint, not the service topology

TCP `mtr` to the PE on both tested ports returned a single responding hop. These are the actual port-8080 results, from separate runs:

```text
# Spoke A, 10:49:21 UTC
HOST: vm-plsov-spoke-a Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.1.2.4          0.0%     5    1.6   3.2   1.5   8.4   3.0

# Spoke B, 11:07:54 UTC
HOST: vm-plsov-spoke-b Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.1.2.4          0.0%     5    2.1   2.0   1.7   2.4   0.2
```

The probe command was:

```bash
timeout 20 mtr -r -n -w -c 5 -i 0.2 --max-ttl 8 \
  --tcp --port 8080 10.1.2.4
```

The PLS NAT addresses and backend do not appear as additional responding hops. A one-hop trace does not mean there is no translation, prove a physical hop count or establish a direct peering path. The endpoint trace needs the backend packet/socket evidence alongside it.

ICMP `mtr`, UDP `mtr` to port 5201, and TCP `mtr` to the raw hub IP emitted report headers **without hop rows**, despite process exit code zero. Preserve that literal result: it is neither a successful reachability assertion nor a quantified 100% application-packet-loss measurement. UDP traceroute is not a substitute for a UDP echo or iperf acceptance test.

These are five-cycle diagnostic samples with TTL capped at eight. Their RTT figures are **not a latency comparison with peering**, and the guest MTU of 1500 is not an end-to-end PMTU measurement.

Both guests' reports include command arguments, UTC timestamps, exit status, stdout and stderr: [spoke A](evidence/diagnostics/guest-spoke-a.json), [spoke B](evidence/diagnostics/guest-spoke-b.json).

## Some diagnostic surfaces simply are not available

Effective routes and effective NSGs were captured successfully for all three **VM NICs**. Attempting the same effective-route query against the two PE NICs and managed PLS NIC returned:

```text
NicMustBeAttachedToRunningVmToGetEffectiveRoutes
A network interface must be attached to a running virtual machine
to get effective routes.
```

That is an API limitation on these managed NICs, not an empty routing table. The [PLS error](evidence/diagnostics/effective-routes-managed-pls-hub.stderr.txt) and both PE errors are retained.

Likewise, the PLS NIC metadata reports `enableIPForwarding: false`. Microsoft's Direct Connect documentation explicitly warns that this value does not describe its functional forwarding behavior. Do not "repair" that managed NIC by treating it like a customer NVA.

Azure Monitor exposed definitions for `PLSBytesIn`, `PLSBytesOut` and `PLSNatPortsUsage`. [The definitions](evidence/diagnostics/pls-metric-definitions.json) are captured; their existence is not a measured traffic counter, saturation result or verified alerting design. Time-series collection remains open.

One collection lesson is worth retaining too: a guest can run successfully while its diagnostic output does not fit the Run Command return channel. The first client report exceeded the collector's transport limit. The complete JSON was already saved on that guest; it was recovered in bounded chunks with length and SHA-256 verification, not reconstructed from a truncated tail.

## Where this differs from traditional peering

This is an initial architectural comparison, **not** a completed head-to-head benchmark:

| Dimension | Direct VNet peering baseline | Direct Connect evidence / remaining question |
|---|---|---|
| Connectivity model | Routed connectivity between selected networks, subject to security and routing | Two TCP ports published through one fixed destination work |
| Address overlap | Ordinary full-VNet peering is not an overlap-resolution mechanism | Identically addressed, unpeered consumers work for the published service |
| Independent initiation | Either side can initiate when routes/security allow | Replies work; hub-initiated access needs a separate design |
| Provider-visible source | Direct path normally retains the workload source IP | Sampled server sources are PLS NAT addresses/ports |
| Routing and gateway transit | Documented peering/service-chaining/gateway-transit mechanisms | PE-next-hop destination preservation and VPN remain untested |
| DNS | Connectivity does not configure application DNS for you | Separate VNet links resolve the same name to the same locally scoped PE address |
| Security controls | Apply routing and NSGs to the peered workloads | Connection approval plus workload controls; PE network-policy enabling unsupported in this preview |
| Availability | Requires healthy application and any path dependencies | No fault, approval-revocation, NAT-pressure or failover test yet |
| Performance | Needs a matched non-overlapping baseline | No controlled RTT distribution, throughput or connection-rate comparison yet |
| Operations/cost | Peering configuration and directional traffic charges | Additional PLS/PE lifecycle, NAT attribution, fixed hourly resources and traffic charges |

The fair overlap alternative is not "peer the identical spokes and hope". It is renumbering, NAT, an application proxy, or another explicitly qualified overlap design. A separate non-overlapping spoke is useful for isolating the performance difference between mechanisms.

Reverse publication is a plausible extension: one PLS in each spoke could target its local `10.1.1.4`, with distinct hub PEs such as `10.0.4.4` and `10.0.4.5`. That would disambiguate the **published services** for hub clients. It has not been deployed here, and would not by itself establish general bidirectional transit.

## Removing the load balancer is not removing the bill

As checked on 3 December 2026, the official preview page specifies **US$0.675 per Direct Connect PLS-hour**, effective 15 October 2026. Its billing guidance identifies service **Virtual Network**, meter **Basic Appliance Unit**. Do not assume the standard PLS pricing model makes this new resource free.

At an illustrative 730 hours, that is **US$492.75 for one PLS alone**. Forward publication plus one reverse PLS per spoke would mean three PLS resources: **US$1,478.25/month before PEs, traffic, VMs, disks, IPs, DNS or a VPN**.

The approved functional core planning allowance was **US$0.75-0.85/hour plus traffic**. Its verified PLS/VM/public-IP subtotal was US$0.7242/hour; exact PE, disk and DNS meters still need completing. This is a planning estimate, not the actual bill or a complete peering break-even analysis.

For a real decision, model spoke count, published-service count, both initiation directions, per-hop traffic charging, and the NAT/proxy/renumbering alternative. Low-traffic fleets can be especially sensitive to fixed PLS resource-hours.

## What must happen before the title gets a definitive answer

The next decisive test leaves `destinationIPAddress=10.0.2.4`, creates a second genuine hub target at `10.0.2.5`, and uses **the same TCP port with destination-specific responses**. Each client then addresses both real hub IPs while an explicit `10.0.0.0/16` UDR selects its local PE.

Passing requires the correct target response and destination-preserving packet/socket evidence for both addresses, plus independently verified replies. A route accepted by ARM, all requests collapsing onto `.4`, or a proxy workaround would not pass. This is a proposed experiment, not a claim that Azure supports that next-hop arrangement.

Other open gates are concurrent matching source tuples, provider-subnet UDR discard/recovery, per-consumer approval isolation, reverse publication, UDP/PMTU/idle-session tests, and a matched peering benchmark.

For on-premises, separate two questions: can the PLS publish a **fixed** service reached over a hub VPN, and can clients retain multiple original on-premises destinations through a PE next hop? A success in the first must not be relabeled as success in the second.

The current preview constraints also matter: limited regions; same-region client/PE/PLS; static destination; two, four, six or eight NAT IP configurations; documented 10-PLS-per-region-per-subscription and up-to-10-Gbps limits; no PE as the configured destination; and no supported enabled PE network policies. These are documentation statements, not limits stress-tested in this lab.

**For now: overlapping consumers and fixed-destination publication pass. Replacing hub peering remains an experimental hypothesis.**

## Evidence and draft status

The accompanying [evidence index and references](references.md) distinguish configuration, application assertions, packet samples, API failures and documentation. The diagnostic bundle contains 34 files covering 31 Azure CLI executions and the decoded guest reports. Public artifact hashes are in its [summary](evidence/diagnostics/summary.json); original identifiers and raw transport records remain private.

The resources are intentionally retained on the lab owner's instruction. No expiry tag triggers deletion. This article is a local draft; it has not been posted to the blog or pushed to the repository's published branch.
