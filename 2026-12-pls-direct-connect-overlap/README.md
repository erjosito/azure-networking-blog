# Private Link as a next hop: connecting overlapping spokes

*Unpublished draft. Findings measured in Spain Central on 3 December 2026.*

Reusing IPv4 address space across Azure VNets is easy until those networks need shared services. Ordinary VNet peering does not connect overlapping address spaces. Renumbering may be impractical, and adding NAT appliances to every spoke creates another infrastructure estate to operate.

Could a private endpoint act as the next hop to shared destinations instead?

**In this lab, yes:** two completely overlapping spokes reached real hub addresses and a simulated on-premises server through their local private endpoints. The destination IP survived; the client source IP did not. That distinction is both what makes the overlap work and the most important limitation for firewall policy.

## The topology

Both spokes use `10.1.0.0/16`, both clients are `10.1.1.4`, and both private endpoints are `10.1.2.4`. There are no VNet peerings. Each endpoint connects to the same hub Private Link service (PLS) Direct Connect resource.

[![Full topology showing overlapping spokes, shared PLS, two zoned NVAs, hub application and VPN-connected simulated site](diagrams/pls-hybrid-topology.png)](diagrams/pls-hybrid-topology.svg)

The site router and application are separate VMs, so reaching the application requires forwarding beyond the VPN endpoint. The NVA pool uses a floating-IP HA-ports internal load balancer; the diagram shows the configured path, **not a tested failover guarantee**.

The PLS has two NAT IP configurations. That requirement is not a requirement for two backend servers: the two NVAs are an independent redundancy design.

## What Direct Connect changes

The feature registration `Microsoft.Network/AllowPrivateLinkserviceUDR` enables **Private Link service Direct Connect**, a public-preview feature at the time of testing. Unlike conventional PLS, which references a Standard Load Balancer frontend, Direct Connect has a static `destinationIPAddress`.

There are two different ways to use the endpoint:

[![Service publication rewrites the PE destination to the configured hub address; routed access preserves the actual site destination](diagrams/pls-destination-behavior.png)](diagrams/pls-destination-behavior.svg)

The second case is the interesting one. A UDR selects where to forward a packet; it does not itself rewrite the destination. **The PLS configured destination remained `10.0.2.4` while clients reached `172.20.1.4`.** This was not simply publishing the on-premises server under a PE address.

The internal load balancer in the diagram belongs to the NVA forwarding design. It is not the frontend of a conventional load-balancer-backed PLS.

## Routing there and back

These are the relevant routes for the illustrated configuration:

| Route location | Destination prefix | Next hop |
|---|---|---|
| Each spoke client subnet | `10.0.0.0/16` | Local PE `10.1.2.4`, type `VirtualAppliance` |
| Each spoke client subnet | `172.20.1.0/24` | Local PE `10.1.2.4`, type `VirtualAppliance` |
| Hub PLS subnet | Hub app `10.0.2.0/24` and site app `172.20.1.0/24` | NVA ILB `10.0.3.10` |
| Hub NVA subnet | Site app `172.20.1.0/24` | VPN gateway, learned through BGP |
| Hub app subnet and GatewaySubnet | PLS NAT subnet `10.0.1.0/27` | NVA ILB `10.0.3.10` |
| Site app subnet | Hub `10.0.0.0/16` | StrongSwan router `172.20.0.4` |

The provider-side site route deliberately matches the learned `/24`. A broader `/16` would lose to the BGP `/24`, bypassing the intended NVA path.

Return traffic targets the **PLS NAT prefix**, not either overlapping spoke prefix. Private Link maintains the connection mapping back to the originating consumer. The on-premises network does not need two contradictory routes for `10.1.0.0/16`.

An accepted route object is not proof of forwarding. The spoke NIC effective routes showed active User routes selecting the PE, and the application responses proved that requests and replies completed.

Why not just use `0.0.0.0/0 -> PE`? For the hub destination, Azure's more-specific `10.0.0.0/8 -> None` route would still win. Local VNet and other more-specific routes also matter. **These results qualify explicit prefixes, not a default-only replacement for peering.**

## What the server actually sees

Both spokes completed **20/20 requests** to the real on-premises address `172.20.1.4:8080`. Each response identified the site VM, echoed the exact request ID, and reported its actual socket endpoints.

One representative connection from each spoke:

| Origin | Client socket | Source seen on-premises | Server socket |
|---|---|---|---|
| Spoke A | `10.1.1.4:40178` | `10.0.1.5:1240` | `172.20.1.4:8080` |
| Spoke B | `10.1.1.4:32808` | `10.0.1.5:1234` | `172.20.1.4:8080` |

The site-side packet capture corroborates the translation and reply:

```text
10.0.1.5.1240 > 172.20.1.4.8080: Flags [S]
172.20.1.4.8080 > 10.0.1.5.1240: Flags [S.]
```

**The destination is preserved, but the source is SNATed by PLS.** No additional NVA SNAT was configured. Both consumers used `10.0.1.5`; two configured NAT addresses do not mean one address is dedicated to each spoke.

[![Measured packet tuples from both spokes, shared PLS source NAT and connection-mapped return traffic](diagrams/pls-site-packet-flow.png)](diagrams/pls-site-packet-flow.svg)

The hub result supports the same distinction: requests to `10.0.2.4` and `10.0.2.5` succeeded while the configured PLS destination stayed `.4`. Those two hub addresses were IP configurations on one NIC; the site application is a separate VM across the VPN.

### The firewall-policy trade-off

An ordinary IP/port ruleset on the hub NVA **cannot reliably identify which spoke originated a connection** in this design. It sees the translated source, not a globally unique spoke identity. Translated ports distinguish connections, but are not stable tenant identifiers.

Per-spoke policy therefore needs another boundary: for example, separate PLS instances with nonoverlapping NAT pools, or authenticated application identities where the enforcement point supports them. Separate PLS instances also multiply fixed cost and operational objects.

PROXY protocol was disabled in this lab. Do not assume its metadata provides transparent spoke attribution to an ordinary forwarding firewall; that would be a different, untested design.

## What a trace can tell you

A short TCP mtr from a spoke to the site server produced:

```text
HOST: vm-plsov-spoke-a Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- ???              100.0     5    0.0   0.0   0.0   0.0   0.0
  2.|-- ???              100.0     5    0.0   0.0   0.0   0.0   0.0
  3.|-- 172.20.1.4        0.0%     5    7.3   7.2   5.5  11.4   2.5
```

The destination answers under its real address. The nonresponding intermediate positions do not mean the application lost packets, nor does the trace enumerate every Azure forwarding component. In particular, it does not expose the PLS NAT address as a convenient, identifiable router hop.

Use the trace to complement effective routes and server socket evidence, not replace them. Five probes are also not a latency or throughput comparison with peering.

## Is this a replacement for peering?

For **consumer-initiated access to shared, nonoverlapping destinations**, it is an interesting overlap solution. It is not equivalent to joining the VNets.

| Consideration | VNet peering | This Private Link design |
|---|---|---|
| Overlapping spoke address space | Ordinary full-VNet peering does not solve overlap | Both identically addressed consumers reached shared destinations |
| Source visibility | Direct paths normally preserve workload source IP | PLS SNAT removes source/spoke identity from ordinary IP rules |
| Initiation direction | Either side can initiate when routing and security allow | Consumer initiation and replies tested; independent hub/site initiation not established |
| Routing | Documented peering and gateway-transit mechanisms | Explicit consumer/provider routes; no automatic exchange of spoke prefixes |
| Security | Network reachability constrained by routing and workload controls | Adds PE connection approval, but retains routing, workload-security and attribution concerns |
| Resilience and performance | Still depend on the complete architecture | NVA failover, stateful continuity, throughput and matched peering performance not measured |
| Cost | Peering traffic charges and shared infrastructure | PLS/PE resource and traffic charges, plus any NVA, LB and gateway infrastructure |

Reverse publication could expose a service in each spoke through distinct hub PEs. That is a service-specific design, not proof of unrestricted bidirectional transit. Likewise, overlapping **destination** networks still need disambiguation: solving duplicate client addresses does not tell an application which of two identically addressed remote servers it intends to reach.

### Compare fixed and per-GB costs

Private Link has the lower variable charge in this same-region comparison, but Direct Connect adds a substantial fixed charge. The following **public USD retail rates**, checked on 3 December 2026, cover one spoke-to-hub crossing; they are not subscription-specific quotes.

| Charge | Same-region VNet peering | PLS Direct Connect with standard PEs |
|---|---|---|
| Per GB transferred in one direction | $0.01 sender egress + $0.01 receiver ingress = **$0.02 combined** | **$0.01** PE data processing in the applicable direction, first 1 PB/month tier |
| 1 GB request plus 1 GB response | **$0.04 combined** across both VNets | **$0.02** total PE data processing |
| Connectivity resource hours | No peering hourly charge | **$0.675/PLS-hour + $0.01/PE-hour** |

Peering bills **both ends of each transfer**. Private Link's inbound and outbound processing meters describe opposite directions at the PE; do not charge both meters for the same one-way GB. The published Direct Connect-specific charge is hourly; the Private Link pricing page lists data processing at the PE, not an additional DC-specific per-GB meter. Private Link processing drops to $0.006/GB in the 1-5 PB tier and $0.004/GB above 5 PB; the examples here stay in the first tier.

For this topology's **one shared PLS and two PEs**, 730 hours gives $492.75 + $14.60 = **$507.35/month fixed**. Let `V` be aggregate GB in both directions across both spokes, counted once per transfer. The simplified connectivity costs are `0.02 Ã— V` for peering versus `507.35 + 0.01 Ã— V` for PLS-DC. At 1,000 GB/month that is **$20 versus $517.35**; the arithmetic crossover is **50,735 GB/month**, approximately 50.7 decimal TB. This is a pricing-model crossover, not a measured performance or billing result.

Sources: [VNet pricing and both-end charging](https://azure.microsoft.com/en-us/pricing/details/virtual-network/), [Private Link pricing](https://azure.microsoft.com/en-us/pricing/details/private-link/), [DC hourly-charge notice](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect), and [retail meter snapshot](evidence/pricing-retail-20261203.json). The standard peering/PE meters are catalogued as `Global`, not Spain-Central-specific prices; this is **same-region peering**, not Global VNet Peering. Cross-region DC is outside this preview's scope.

These figures exclude NVAs, load-balancer processing, VPN/gateway charges, any other applicable data transfer, taxes and negotiated discounts. Extra PLS instances for separate source-identity boundaries increase the fixed charge. Peering also cannot connect this overlapping layout unchanged: renumbering, NAT or proxies belong in the complete alternative cost.

## Boundaries that matter before using this design

The measured scope is TCP 8080, explicit destination prefixes, and sequential clients in Spain Central. Concurrent identical five-tuples, UDP, PMTU, NAT scale, default-only routing and NVA failure/recovery remain unqualified. Two zoned NVAs and a healthy load-balancer probe do not, on their own, prove HA or stateful session preservation.

The preview also has region, placement, destination and network-policy restrictions. The two PLS NAT configurations are not backend redundancy, and enabling PE network policies is not supported by the preview configuration used here.

Most importantly, the [Direct Connect documentation](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect) describes custom routing but also warns in troubleshooting about forwarding/NAT between PLS and its destination. Successful lab forwarding through the illustrated NVA path does **not** resolve that supportability ambiguity. Validate the intended architecture with Microsoft before treating this preview behavior as a supported production pattern.

## Takeaway

**A PE selected as a UDR next hop carried traffic to real shared destinations, including a server across a hub VPN, without peering the overlapping spokes.** Destination preservation makes this more than a fixed-service alias; source NAT makes it less than transparent VNet connectivity.

That is the architectural choice: reusable client IPv4 space in exchange for explicit routing, connection-oriented return mappings, and lost source-based spoke identity at the shared firewall.

## Evidence and references

Full command output stays in the supporting evidence rather than the narrative:

- [On-premises result and scope](evidence/pe-to-site/summary.json), [client responses and traces](evidence/pe-to-site/spoke-a.json), [site packets](evidence/pe-to-site/site-packets.json), and [active route configuration](evidence/pe-to-site/routes-during.json).
- [Two-destination hub result](evidence/pe-next-hop-20261203t1135z/summary.json) and [full evidence index](references.md).
- Microsoft documentation: [PLS Direct Connect](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect), [HA ports](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-ha-ports-overview), and [Azure routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview).
