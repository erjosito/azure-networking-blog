# Azure UDR ECMP: redundant next hops are not redundant service

**Published:** 2026-12-02
**Status:** Architecture discussion. No deployment, failure test, convergence measurement, or throughput benchmark was performed for this post.

Azure now supports [equal-cost multipath routing in user-defined routes](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#equal-cost-multipath-routing-for-user-defined-routes-public-preview), currently in public preview.

Pointing one route at two firewalls might appear to provide active-active redundancy without a load balancer. However, if one firewall stops forwarding and its IP remains in the route, traffic assigned to that next hop can still blackhole. ECMP distributes traffic; it does not, by itself, determine whether an appliance can deliver it.

That distinction leads to a more useful question: where does native UDR ECMP add something that Azure Load Balancer or BGP does not already provide?

## What the feature actually supplies

A route can use the `VirtualApplianceEcmp` next-hop type with **2 to 16 next-hop IP addresses**. The subscription containing the route must register `Microsoft.Network/AllowEcmpInRoute`, and configuration requires tooling that supports the new route shape.

Azure first performs normal route selection, then distributes traffic across the selected route's next hops. This is one multipath route, not several competing UDRs with the same destination prefix.

The documented limitations are central to the design:

- Multiple next hops do not guarantee appliance failover.
- ECMP does not synchronize appliance session state or guarantee return-path symmetry.
- Changing membership can affect active connections.
- Every appliance still needs working forwarding, security policy, and destination reachability.

Do not infer a particular hash algorithm, perfectly even utilization, resilient hashing, or hitless membership changes from the existence of ECMP. Those are separate properties to establish.

![An ECMP route retains healthy NVA A and failed NVA B; traffic selected for B blackholes until its next hop is withdrawn.](assets/ecmp-failure.svg)

[Editable draw.io source](assets/ecmp-failure.drawio)

## Two firewall VMs: usually keep the load balancer

For ordinary NVA redundancy, an internal Standard Azure Load Balancer with HA ports remains the more straightforward starting point, subject to the vendor's supported architecture.

It already provides health-probed backend selection. A common basic configuration uses a TCP probe against the appliance's SSH port, although the supported and recommended probe depends on the vendor. Replacing ALB with direct ECMP to individual VMs removes that health mechanism unless something else supplies it.

Building a controller from scratch means owning probes, failure thresholds, recovery hysteresis, route writes, controller availability, permissions, throttling, and operational diagnostics. Management-plane updates also introduce a convergence dependency that load-balancer backend health does not handle through UDR updates.

For a small NVA deployment, operating that controller may cost more and introduce more complexity than retaining the load balancer.

There is a symmetry distinction too. [HA ports can provide flow symmetry in supported single-load-balancer configurations](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-ha-ports-overview#flow-symmetry). Native ECMP does not supply an equivalent guarantee across independent stateful appliances.

## Sophisticated health checks: a real argument, with a qualification

A successful TCP probe against the SSH port proves that a listener is reachable, not that the appliance can inspect and forward production traffic, use a downstream tunnel, or reach a required destination.

Azure Load Balancer is not restricted to SSH or TCP probes. It supports [TCP, HTTP, and HTTPS probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview). If an appliance exposes a supported readiness endpoint whose response reflects forwarding health, ALB can consume that result.

Using a richer endpoint depends on what the appliance vendor supports. A commercial NVA may not permit arbitrary scripts, an extra HTTP server, or modification of its vendor-provided probe endpoint, so custom readiness logic is not always an option.

An external controller can therefore add something useful: **vendor-independent synthetic checks through an otherwise unmodified NVA**. For example, it could verify an HTTPS transaction through inspection or connectivity through a specific tunnel while the appliance's management plane remains responsive.

However, that is an argument for external health-driven steering, not uniquely for ECMP. Automating ALB backend membership is another possible implementation, with its own management-plane tradeoffs.

The stronger routing-specific case appears when health depends on the destination:

| Appliance | Site X | Site Y |
|---|---|---|
| NVA A | Reachable | Unreachable |
| NVA B | Unreachable | Reachable |

One global health decision for a single ALB backend pool cannot express both choices. A controller can select A for X, B for Y, and ECMP for destinations with several eligible paths.

BGP may already express those reachability changes more naturally. A custom controller becomes interesting when eligibility depends on checks that ordinary route presence does not capture, or when an existing controller already owns that intelligence.

## What an external control plane would look like

The useful abstraction is a route reconciler, not a script that deletes a route when a ping fails.

It needs independent evidence for each candidate path:

![Independent probe subnets use fixed single-next-hop routes through each NVA. Probe results feed an external controller that updates a separate production route.](assets/external-health-control.svg)

[Editable draw.io source](assets/external-health-control.drawio)

The probe routes must remain independent of production membership. Otherwise, a probe intended to test A might follow B after A is withdrawn and falsely report that A recovered.

The transaction must exercise the relevant forwarding path. A connection originating on the appliance itself is not necessarily equivalent to transit traffic. Where symmetry matters, the probe's return path also needs deliberate steering.

A production controller would need multiple responders or vantage points, hysteresis, stale-telemetry handling, serialized writes, and alerts. Missing telemetry is not proof that every appliance failed.

The route output has three distinct states:

| Eligible next hops | Desired route |
|---|---|
| 2 to 16 | `VirtualApplianceEcmp` |
| 1 | Ordinary `VirtualAppliance` |
| 0, with confirmed failure | Explicit `None` route if policy requires fail-closed behavior |

The one-survivor case matters because ECMP requires at least two next hops. Update the existing route and validate the route-type transition rather than assuming a one-element ECMP list is accepted.

Deleting the last route can expose a system or BGP fallback and bypass inspection. Failure behavior must be intentional.

The controller should have one active writer, narrowly scoped permissions, and clearly separated ownership from infrastructure-as-code tooling. It must distinguish an accepted ARM operation, saved route configuration, and observed data-plane recovery.

The outage window includes detection, decision, ARM update, and forwarding convergence. None of those timings were measured here. Existing stateful sessions may still fail after traffic moves.

## The more compelling example: two regional hubs

Consider a spoke connected directly to two hubs, one in each region. Each hub has an NVA cluster behind its own internal Standard Load Balancer.

![Proposed spoke ECMP route to two directly peered regional hubs, each with a Standard internal ALB, two NVAs, and a hybrid gateway. An external controller manages regional eligibility, with separate return-path advertisement and inspection requirements.](assets/dual-region-transit.svg)

[Editable draw.io source](assets/dual-region-transit.drawio)

This diagram shows proposed outbound paths, not a complete symmetric routing configuration or a tested deployment.

The responsibilities now have a clear boundary:

| Layer | Responsibility |
|---|---|
| Regional ALB | Select healthy local NVA instances |
| External controller | Determine which regional transit paths can deliver traffic |
| UDR ECMP | Distribute traffic across eligible regional endpoints |
| Hybrid routing | Make spoke prefixes reachable from on-premises through eligible hubs |

The regional ALB handles individual NVA failures, while the external controller detects failures of an entire hub's inspection service or downstream connectivity that neither regional ALB can handle alone.

### First gate: establish support for the exact next hops

Ordinary UDRs support internal load-balancer frontend IPs as virtual-appliance next hops. Global peering's documented load-balancer restriction concerns **Basic** Load Balancer, not a blanket prohibition on Standard internal load balancers.

But those facts are not proof that the new ECMP route supports multiple internal ALB frontends across globally peered hubs.

**That exact combination remains unverified in this discussion.** Confirm current platform support and validate both paths before treating this as a deployable reference architecture.

### Active-active is not regional preference

With both regional next hops eligible, ECMP uses both. It does not mean "prefer the local hub, use the remote hub only on failure."

That brings cross-region latency, peering charges, and potentially different egress addresses. It is also not a promise that an individual flow can combine the capacity of both hubs.

If the requirement is local-primary/remote-backup, a controller can switch a conventional single-next-hop UDR. That is regional UDR failover, but it does not require the ECMP feature.

### Two regional ALBs do not solve cross-region symmetry

The regional ALBs make independent decisions. Their local flow-symmetry behavior does not ensure that on-premises return traffic chooses the same regional hub as the spoke's outbound traffic.

A stateful design needs an explicit answer: supported SNAT behavior, deliberate return-path steering, or a vendor architecture that accommodates the paths and state involved.

Advertising the same spoke prefix through both hubs does not solve this. Equal-cost reachability in both directions is not the same as symmetric inspection.

## Hybrid connectivity adds another control-plane responsibility

The spoke cannot select both hubs with `UseRemoteGateways`. It may select one, but neither remote-gateway selection is needed when UDRs steer traffic to the NVA services.

`AllowGatewayTransit` and `UseRemoteGateways` are not the mechanism that makes these two NVA next hops usable. Configure peering connectivity and forwarded-traffic permissions as required by the actual paths.

For ExpressRoute or BGP-enabled VPN, the on-premises network still needs routes back to the spoke through the intended hubs. An explicit advertisement option is [advertised gateway prefixes](https://learn.microsoft.com/en-us/azure/virtual-network/advertised-gateway-prefixes-overview), configured through `summarizedGatewayPrefixes` on **each gateway-hosting hub VNet**.

The property can advertise configured prefixes independently of the hub's own address space. Follow its prefix rules, include the required hub address space coverage, and verify the actual advertised routes. Do not assume that dual peering alone creates the required hybrid advertisements.

Advertising a prefix does not create its forwarding path. Each hub also needs a valid route from its gateway toward the spoke through its local inspection service. Typically, this means appropriately specific GatewaySubnet UDRs pointing at the local ALB, plus working post-inspection forwarding. A broad summary may lose to more-specific peering routes. Keep required gateway route propagation enabled.

The critical failure case is:

1. Hub A's NVA service stops forwarding.
2. Its ExpressRoute or VPN gateway remains healthy.
3. The controller removes A from the spoke's ECMP route.
4. On-premises still learns the spoke prefix through gateway A and sends traffic into the broken path.

**Removing an ECMP next hop does not withdraw a BGP advertisement.**

The design therefore needs coordinated handling of regional next-hop eligibility and on-premises path selection. Changing advertised prefixes is one mechanism to investigate, but its withdrawal behavior, any fallback to default advertisements, and timing must be established. It is not a built-in liveness protocol.

Alternative mechanisms might act on the on-premises routing policy or a BGP-capable control plane. The right choice depends on who owns those devices and what failure signal they can consume.

This coordination spans separate operations, not an atomic bidirectional failover. Recovery ordering, partial updates, and regional management-plane outages belong in the design.

The controller must also survive the failure it is meant to handle. Hosting the only writer and all probes inside hub A would undermine regional redundancy.

## Another candidate: scale already-HA forwarding endpoints

The ECMP documentation also explicitly mentions Azure Virtual Network routing appliances.

These are managed forwarding resources with [built-in HA and zone resilience](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-routing-appliance-overview#high-availability-and-load-balancing-guidance). ECMP across such endpoints is conceptually different from ECMP across two individual firewall VMs: each next hop already has an availability mechanism underneath it.

The potential use is aggregate forwarding capacity. Actual support boundaries, quotas, throughput distribution, and behavior on logical-appliance failure still need validation. ECMP does not make the entire endpoint infallible.

Managed routing appliances also do not replace firewall inspection. This is a forwarding-capacity use case, not an equivalent security service.

## What to test before recommending the regional design

Start with support confirmation, then test the smallest topology that can disprove the assumptions:

- Establish traffic through each regional ALB separately, then through the combined ECMP route.
- Capture both directions and identify the actual NVA and hub selected, not just endpoint reachability.
- Disable forwarding while leaving appliance management and the normal health endpoint responsive.
- Test individual NVA failure, full-cluster failure, and downstream-path failure separately.
- Verify the ECMP-to-single-next-hop transition, readmission, and effects on established connections.
- Check on-premises route selection during each failure, including whether the failed hub continues advertising the spoke.
- Measure outage from the traffic generator, including detection and route propagation, rather than reporting ARM completion as recovery.
- Test controller loss, stale probe results, ARM write failure, and fail-closed behavior without accidentally enabling an inspection bypass.

No claim of regional redundancy is complete until both forward and return traffic work through failure and recovery.

## Bottom line

UDR ECMP is a useful **multipath forwarding primitive**, not a complete NVA availability solution.

For two ordinary firewall VMs, a supported ALB design is usually the simpler starting point. Richer health checks become a credible reason for external control when vendor appliances cannot expose suitable readiness signals, but ECMP is only one possible steering mechanism.

The more distinctive use case is hierarchical availability: ALB handles local NVA failures, while an external controller manages eligibility across regional services or destination-specific paths.

For regional failover, ordinary single-next-hop UDRs that operators switch manually remain a reasonable alternative. Keeping ALB for local NVA redundancy and documenting a manual hub-switchover procedure avoids the cost and complexity of a custom controller. The tradeoff is a longer outage while operators detect the failure and change the routes, including any required return-path routing changes. Where the recovery-time requirement allows that delay, the simpler design may be preferable.

Automated cross-region steering is worth considering when its recovery or path-selection benefits justify operating another control plane. That control plane must select usable outbound paths, preserve the required inspection behavior, and ensure the return routes do not keep sending traffic into a failed service.

## References

- [UDR ECMP overview, prerequisites, and limitations](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#equal-cost-multipath-routing-for-user-defined-routes-public-preview)
- [Configure ECMP routing](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-create-route-table#configure-ecmp-routing-optional)
- [Azure Load Balancer health probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview)
- [HA ports and flow-symmetry boundaries](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-ha-ports-overview)
- [VNet peering, service chaining, and global-peering constraints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Advertised gateway prefixes](https://learn.microsoft.com/en-us/azure/virtual-network/advertised-gateway-prefixes-overview)
- [Azure Virtual Network routing appliance overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-routing-appliance-overview)
- [Related post: GatewaySubnet peering routes and summarized inspection UDRs](../2026-10-disable-peering-route-propagation/)
