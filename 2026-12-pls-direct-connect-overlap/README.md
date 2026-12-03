# Private Link as a next hop: overlapping spokes without peering

**Draft - not published.** Measured in Spain Central on **3 December 2026**: **80/80 TCP requests to real hub IPs succeeded through private endpoints used as UDR next hops, preserving the original destinations.** VPN, reverse publication and a matched peering performance comparison remain untested.

Can two spokes use exactly the same address space, including identical client and private endpoint IPs, and reach real hub addresses without peering? **Yes, for the explicit-prefix configuration tested here.** The clients addressed `10.0.2.4` and `10.0.2.5`, not the private endpoint. Both destinations worked.

This changes the conclusion of the initial draft, which had only validated connections **to** the endpoint. The decisive result is a connection **through** a PE next hop to a second real IP while the PLS configured destination stays fixed at the first one.

That is more than fixed-service publication, but not proof of feature parity with peering. Source NAT remains, both tested destinations were on **one NIC/VM**, and the route was an explicit hub prefix rather than a default-only route.

## What that feature flag actually enables

`Microsoft.Network/AllowPrivateLinkserviceUDR` enables **Private Link service Direct Connect**, currently in public preview. Unlike conventional Private Link service (PLS), which references a Standard Load Balancer frontend, Direct Connect publishes a **static privately routable destination IP** without that load balancer.

The [Direct Connect documentation](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect) describes UDR-related scenarios and on-premises publication. Rather than infer the consumer-next-hop behavior from the feature's name, this lab tests it with real destinations and packet/socket evidence. An observed preview configuration is not, by itself, a Microsoft support statement.

Keep the two configurations separate:

```text
Addressed-PE control:
  client sends to 10.1.2.4:8080
  PE -> PLS -> configured destination 10.0.2.4:8080

Measured routed experiment:
  client sends to 10.0.2.5:8080
  UDR selects PE 10.1.2.4
  PLS -> actual destination 10.0.2.5:8080
  original destination survives; source is translated
```

In the second case, the UDR itself does not change the packet's destination.

## The intentionally repetitive address plan

Everything deployed for this first stage is in Spain Central, one of the preview's listed regions.

| Component | Hub | Spoke A | Spoke B |
|---|---|---|---|
| VNet | `10.0.0.0/16` | `10.1.0.0/16` | `10.1.0.0/16` |
| Application/client VM | `10.0.2.4`, temporary secondary `10.0.2.5` | `10.1.1.4` | `10.1.1.4` |
| Private endpoint | None in this stage | `10.1.2.4` | `10.1.2.4` |
| PLS NAT addresses | `10.0.1.4`, `10.0.1.5` | None | None |
| Private DNS answer | Not used by hub | `hub.lab.internal -> 10.1.2.4` | `hub.lab.internal -> 10.1.2.4` |

Both PEs reference the same hub PLS, whose `destinationIPAddress` remains `10.0.2.4`. There are **no peerings, load balancers, VPN gateways, NVAs or application proxies** in this topology. The hub route table is associated with the PLS subnet and the spoke tables with the client subnets. All were empty before the experiment; only the two client tables received the temporary hub-prefix UDR.

![Measured topology: two fully overlapping spokes route real hub destinations through their local PEs](diagrams/pls-overlap-topology.png)

The diagram shows the experiment phase, not the retained post-test state. The secondary IP and temporary UDRs have since been removed. The two hub IPs are **two genuine Azure IP configurations on the same NIC**, not two independent backend hosts.

The hub runs a synthetic HTTP echo on TCP 8080 and 9090. Replies contain the hostname, request ID, socket peer and local socket destination. The clients disable HTTP proxy use and open fresh connections.

The three Ubuntu VMs are `Standard_B2ts_v2`, with 1 GiB nominal memory. Azure NIC metadata reports accelerated networking disabled; guest `eth0` MTU is 1500. These are inexpensive functional probes, not a platform throughput testbed.

Each VM has a Standard public IP for explicit bootstrap/management egress. Workload NSGs deny unmatched inbound traffic, including public SSH and application access. Management uses Azure Run Command. **Every application probe targets private addresses.**

[VNet and subnet configuration](evidence/diagnostics/vnets.json), [NICs](evidence/diagnostics/nics.json), [NSGs](evidence/diagnostics/nsgs.json), [PLS](evidence/diagnostics/private-link-service.json) and [PE connections](evidence/diagnostics/private-endpoints.json) preserve the actual configuration.

## The decisive experiment: address the real hub IP, not the endpoint

The test kept the PLS destination fixed and left the echo application unchanged:

1. Assign `10.0.2.5` as a genuine secondary IP on the hub NIC and configure it in Linux. Local requests to `.4` and `.5` on the same TCP port must report distinct actual socket addresses.
2. Add `10.0.0.0/16 -> VirtualAppliance:10.1.2.4` to each **client subnet's** route table. Leave PE subnets separate and their network policies disabled.
3. Verify that both VM NIC effective route tables actually select that user route. An accepted ARM route object alone is not the gate.
4. From each client at `10.1.1.4`, open 20 fresh TCP 8080 connections to `.4` and 20 to `.5`, with unique echoed request IDs. Bracket them with addressed-PE controls, and capture client/provider SYNs and TCP `mtr`.
5. Remove the exact temporary routes and secondary Azure/guest address, stop captures, and verify the original configuration and addressed-PE controls again.

The route command for A was the following, repeated for B's route table:

```bash
az network route-table route create \
  --resource-group "$RG" --route-table-name rt-plsov-spoke-a \
  --name d3-hub-via-pe --address-prefix 10.0.0.0/16 \
  --next-hop-type VirtualAppliance --next-hop-ip-address 10.1.2.4
```

The result was **PASS**, not just "route accepted":

| Client | Requested real destination | Correct replies | Server's actual local destination |
|---|---|---|---|
| Spoke A, `10.1.1.4` | `10.0.2.4:8080` | 20/20 | `10.0.2.4:8080` |
| Spoke A, `10.1.1.4` | `10.0.2.5:8080` | 20/20 | `10.0.2.5:8080` |
| Spoke B, `10.1.1.4` | `10.0.2.4:8080` | 20/20 | `10.0.2.4:8080` |
| Spoke B, `10.1.1.4` | `10.0.2.5:8080` | 20/20 | `10.0.2.5:8080` |

These are **80 routed requests**, separate from 20 addressed-PE controls while the UDRs were active and another 20 after restore. The spoke runs were sequential; this does not establish simultaneous identical-five-tuple behavior.

Here are selected client-report and server-response fields from two actual A requests, on the **same TCP port**:

```json
{"requested":"10.0.2.4:8080","clientSocket":["10.1.1.4",60764],
 "peer":["10.0.1.5",3318],"local":["10.0.2.4",8080],"status":200}
{"requested":"10.0.2.5:8080","clientSocket":["10.1.1.4",53746],
 "peer":["10.0.1.5",3316],"local":["10.0.2.5",8080],"status":200}
```

The echo's `local` field comes from the accepted socket's `getsockname()`, not from a label supplied by the client. The app file hash matched before/after; there was no application rewrite, proxy, tunnel or guest DNAT rule. Each response also matched its exact request ID and hub hostname.

The provider capture independently shows the second address:

```text
2026-12-03 11:39:00.056177 IP 10.0.1.5.3316 > 10.0.2.5.8080:
  Flags [S], seq 2366269845, win 64240,
  options [mss 1398,sackOK,TS val 3836274599 ecr 0,nop,wscale 7], length 0
```

The translated peer port `3316` ties this SYN to the `.5` socket response above. The capture proves a forward packet arrived at `.5`; the completed HTTP response and matching ID prove the reply reached the originating client. Neither is inferred solely from routing configuration.

![Actual addressed-PE and real-destination packet tuples, including completed replies](diagrams/pls-packet-transformations.png)

The distinction matters: when the client addresses the PE, publication delivers to configured `.4`. When it addresses real `.5` through the PE next hop, the packet retains `.5`. The observed source is still translated to `10.0.1.5`, which also avoids an ambiguous route back to either overlapping client prefix.

Scope of the capture: the provider sample is capped at 64 inbound SYN packets and covers A, including some mtr probes. Both clients have complete HTTP assertions and separate bounded SYN samples for each real destination. This is not a complete bidirectional PCAP archive.

[D3 summary and hashes](evidence/pe-next-hop-20261203t1135z/summary.json), [active A routes](evidence/pe-next-hop-20261203t1135z/routes-active-spoke-a-0.json), [B routes](evidence/pe-next-hop-20261203t1135z/routes-active-spoke-b-0.json), [A requests/packets/traces](evidence/pe-next-hop-20261203t1135z/guest-spoke-a.json), [B](evidence/pe-next-hop-20261203t1135z/guest-spoke-b.json), [provider packets](evidence/pe-next-hop-20261203t1135z/guest-hub-finish.json).

## The earlier addressed-PE control, kept separate

Before D3, the first readiness run completed **80/80 addressed-PE requests**: 20 per port from each spoke. The baseline diagnostic pass completed another **20/20**, five per port from each spoke. Every diagnostic response matched the hub hostname, request ID and requested backend port. Direct requests to `10.0.2.4:8080` timed out from both spokes before the UDR was installed.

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

The Azure VM NIC effective route tables add the missing distinction. These selected **baseline** rows are identical in both spokes:

| Prefix | Source | State | Next hop |
|---|---|---|---|
| `10.1.2.4/32` | Default | Active | `InterfaceEndpoint` |
| `10.1.0.0/16` | Default | Active | `VnetLocal` |
| `10.0.0.0/8` | Default | Active | `None` |
| `0.0.0.0/0` | Default | Active | `Internet` |

The local PE has its host route. The real hub address instead matches the RFC1918 discard route. This is consistent with the successful PE connections and failed raw hub-IP control.

During D3 both NICs additionally showed the decisive row:

| Prefix | Source | State | Next hop | Next-hop IP |
|---|---|---|---|---|
| `10.0.0.0/16` | User | Active | `VirtualAppliance` | `10.1.2.4` |

That route wins for both real hub destinations, and the application result proves forwarding through the selected next hop.

It also explains a trap in the original default-route proposal: adding only `0.0.0.0/0 -> PE` would not beat the more-specific `10.0.0.0/8 -> None` route for this hub. **This experiment validates the explicit prefix, not a default-only configuration.** Local VNet routes and more-specific routes still matter for other destinations.

The hub VM's effective routes include `10.0.0.0/16 -> VnetLocal`, covering the observed `10.0.1.5` reply destination. Do not mistake the hub **VM's** route table for visibility into the managed PLS NIC.

[Full spoke A routes](evidence/diagnostics/effective-routes-spoke-a.json), [spoke B routes](evidence/diagnostics/effective-routes-spoke-b.json), [hub routes](evidence/diagnostics/effective-routes-hub.json) and [route-table associations](evidence/diagnostics/route-tables.json) are included.

## Mtr sees the addressed destination, including the real hub IPs

D3 captured six TCP mtr reports: PE, real `.4` and real `.5`, from **each** spoke. Below are the actual destination rows, grouped by the target passed to mtr:

```text
# Spoke A -> PE 10.1.2.4, 11:39:00 UTC
HOST: vm-plsov-spoke-a Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.1.2.4          0.0%     5    1.6   2.5   1.4   5.6   1.8

# Spoke A -> real hub 10.0.2.4, 11:39:06 UTC
HOST: vm-plsov-spoke-a Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.0.2.4          0.0%     5    1.7   1.8   1.7   2.0   0.1

# Spoke A -> real hub 10.0.2.5, 11:39:12 UTC
HOST: vm-plsov-spoke-a Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.0.2.5          0.0%     5    2.3   3.1   1.6   8.0   2.7

# Spoke B -> PE 10.1.2.4, 11:40:20 UTC
HOST: vm-plsov-spoke-b Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.1.2.4          0.0%     5    2.1   1.9   1.7   2.1   0.2

# Spoke B -> real hub 10.0.2.4, 11:40:27 UTC
HOST: vm-plsov-spoke-b Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.0.2.4          0.0%     5    1.9   2.1   1.8   2.7   0.3

# Spoke B -> real hub 10.0.2.5, 11:40:33 UTC
HOST: vm-plsov-spoke-b Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 10.0.2.5          0.0%     5    2.0   1.8   1.7   2.0   0.1
```

The probe command was:

```bash
timeout 20 mtr -r -n -w -c 5 -i 0.2 --max-ttl 8 \
  --tcp --port 8080 "$TARGET"
```

The reported hop is the **addressed destination**: PE for the control, real hub IP for the routed test. The PLS NAT address is not exposed as an extra responding router. One responding hop does not mean no translation, a single physical hop or the same path/semantics as peering. Interpret the trace alongside the backend socket and packet evidence.

In the **earlier no-UDR baseline**, TCP mtr to the raw hub IP emitted only a header, without hop rows. The new successful hub-IP traces above must not be confused with that baseline. Earlier ICMP and UDP-5201 traces also had no hop rows despite exit code zero; those do not establish UDP/ICMP application support. UDP traceroute is not a UDP echo or iperf acceptance test.

These are five-cycle diagnostic samples with TTL capped at eight. Their RTT figures are **not a latency comparison with peering**, and the guest MTU of 1500 is not an end-to-end PMTU measurement.

Both D3 reports include the full commands, UTC timestamps, exit status, stdout and stderr: [spoke A](evidence/pe-next-hop-20261203t1135z/guest-spoke-a.json), [spoke B](evidence/pe-next-hop-20261203t1135z/guest-spoke-b.json). The separate [earlier A](evidence/diagnostics/guest-spoke-a.json) and [B](evidence/diagnostics/guest-spoke-b.json) reports retain the baseline traces.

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
| Connectivity model | Routed connectivity between selected networks, subject to security and routing | Explicit-prefix PE next hop retained two real destinations on one NIC, TCP 8080; addressed-PE controls also work |
| Address overlap | Ordinary full-VNet peering is not an overlap-resolution mechanism | Identically addressed, unpeered consumers work for the published service |
| Independent initiation | Either side can initiate when routes/security allow | Replies work; hub-initiated access needs a separate design |
| Provider-visible source | Direct path normally retains the workload source IP | Sampled server sources are PLS NAT addresses/ports |
| Routing and gateway transit | Documented peering/service-chaining/gateway-transit mechanisms | Explicit hub-prefix forwarding passed; no automatic prefix exchange observed/configured; default-only and VPN not tested |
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

## What this proves, and where the boundary still is

The user's central hypothesis passed: **a PE can be the selected virtual-appliance next hop for real hub destinations in this tested configuration.** All traffic did not collapse to the configured PLS destination. Calling this merely a fixed-service alias would contradict the observed `.5` packets and socket.

The narrow result matters as much as the positive one: both addresses were on one NIC/VM in one region, application acceptance was TCP 8080, the clients ran sequentially, and the route was `10.0.0.0/16`, not `0.0.0.0/0`. There was no pre-UDR guest application probe to `.5` because it did not yet exist; its baseline effective route was the same discard as `.4`. No cross-NIC/backend-network reachability is claimed.

Cross-NIC destinations, a carefully controlled default-route test, concurrent matching source tuples, provider-subnet UDR discard/recovery, per-consumer approval isolation, reverse publication, UDP/PMTU/idle sessions and a matched peering benchmark remain open. Local/overlapping **destination** prefixes also still need unambiguous routing; solving overlapping client sources does not identify which of two identically addressed remote targets an application intends.

For on-premises, separate two questions: can the PLS publish a **fixed** service reached over a hub VPN, and can clients retain multiple original on-premises destinations through a PE next hop? A success in the first must not be relabeled as success in the second.

The current preview constraints also matter: limited regions; same-region client/PE/PLS; static destination; two, four, six or eight NAT IP configurations; documented 10-PLS-per-region-per-subscription and up-to-10-Gbps limits; no PE as the configured destination; and no supported enabled PE network policies. These are documentation statements, not limits stress-tested in this lab.

This is promising for estates that can reuse spoke/client IPv4 space while keeping shared destination prefixes distinct and accepting SNAT. It does not supply peering's route exchange, source-address transparency, arbitrary protocol support or independent hub/on-premises initiation into either identical spoke.

## Restore and retained state

The decisive result was recorded at **11:41 UTC**; restore completed at **11:44 UTC**. Both temporary client routes and the secondary Azure/guest address were removed, the capture was stopped, original hub NIC and PLS configuration snapshots matched, and the original RFC1918 discard again selected the raw hub address. Both clients then passed another 10/10 addressed-PE requests, and direct `.4` requests again timed out.

The six guest reports, configuration before/during/after and [restore assertions](evidence/pe-next-hop-20261203t1135z/closure.json) are retained. The test did not require a new VM, a second PLS, a proxy or a change to the PLS destination. **All core resources remain running**, as requested.

## Evidence and draft status

The accompanying [evidence index and references](references.md) distinguish configuration, application assertions, packet samples, API failures and documentation. The new D3 bundle contains **30 files covering 29 Azure executions**, with six decoded guest reports and byte-level hashes in its [summary](evidence/pe-next-hop-20261203t1135z/summary.json). The earlier 34-file diagnostic and 12-file readiness bundles remain separate, not retrospectively relabeled as routed results. Original identifiers and raw transport records remain private.

Both figures have self-contained PNG/SVG versions and editable draw.io/Excalidraw sources in [diagrams](diagrams/). Azure icon proportions are preserved; the packet diagram uses actual sampled tuples, not hypothetical ports.

The resources are intentionally retained on the lab owner's instruction. No expiry tag triggers deletion. This article is a local draft; it has not been posted to the blog or pushed to the repository's published branch.
