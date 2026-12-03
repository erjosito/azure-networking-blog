# Evidence and references

Status: unpublished draft, 2026-12-03. D3 explicit-prefix PE-next-hop forwarding passed 80/80 TCP 8080 requests with distinct real destinations. VPN, cross-NIC backends, default-only routing and the peering performance baseline remain untested.

## Evidence provenance

The source is the dedicated `pls-direct-connect-overlap` lab in the local `erjosito/net-lab-builder` worktree. This post includes self-contained sanitized copies; it does not depend on an unpublished lab branch URL.

| Evidence | What it establishes |
|---|---|
| [D3 result and hashes](evidence/pe-next-hop-20261203t1135z/summary.json) | 80/80 routed requests, exact scope/limitations, 29 Azure executions and sanitized artifact hashes |
| [D3 command ledger](evidence/pe-next-hop-20261203t1135z/command-ledger.json) | Before/during/after command arguments, timestamps, exit codes and decoded-report references |
| [D3 PLS before](evidence/pe-next-hop-20261203t1135z/pls-before.json), [after](evidence/pe-next-hop-20261203t1135z/pls-after.json) | `destinationIPAddress=10.0.2.4`, unchanged PLS configuration |
| [Secondary NIC assignment](evidence/pe-next-hop-20261203t1135z/nic-add-secondary.json), [restored NIC](evidence/pe-next-hop-20261203t1135z/nic-after.json) | Genuine Azure `.5` IP configuration on the existing hub NIC; removed afterward |
| [D3 A active routes](evidence/pe-next-hop-20261203t1135z/routes-active-spoke-a-0.json), [B](evidence/pe-next-hop-20261203t1135z/routes-active-spoke-b-0.json) | Active user `/16` route selects `VirtualAppliance:10.1.2.4` for both real hub targets |
| [D3 guest A](evidence/pe-next-hop-20261203t1135z/guest-spoke-a.json), [B](evidence/pe-next-hop-20261203t1135z/guest-spoke-b.json) | 20 requests per real IP per client, echoed IDs/local destinations, target-specific SYN samples and all six TCP mtr reports |
| [D3 provider start](evidence/pe-next-hop-20261203t1135z/guest-hub-start.json), [finish](evidence/pe-next-hop-20261203t1135z/guest-hub-finish.json) | Local `.4`/`.5` controls, representative destination-preserving SYNs, SNAT source, unchanged app hash, removed guest alias and stopped capture |
| [D3 restore A](evidence/pe-next-hop-20261203t1135z/guest-restore-spoke-a.json), [B](evidence/pe-next-hop-20261203t1135z/guest-restore-spoke-b.json), [closure](evidence/pe-next-hop-20261203t1135z/closure.json) | Twenty fresh PE controls after restore, raw hub `.4` unreachable again, restored state and core retained |
| [Initial readiness summary](evidence/core-20261203T1008Z/summary.json) | Earlier 80/80 addressed-PE requests; not concurrent identical tuples |
| [Initial spoke A](evidence/core-20261203T1008Z/ready-spoke-a.json), [spoke B](evidence/core-20261203T1008Z/ready-spoke-b.json) | Original application results and client packet samples |
| [Diagnostic summary](evidence/diagnostics/summary.json) | Twenty additional requests, assertions, limitations and byte-level public artifact hashes |
| [Azure command ledger](evidence/diagnostics/command-ledger.json) | All 31 executions, pinned-subscription command shape, timestamps, exit codes and output references |
| [PLS](evidence/diagnostics/private-link-service.json), [PEs](evidence/diagnostics/private-endpoints.json) | Fixed backend, two NAT configurations, both approved consumer connections |
| [VNets](evidence/diagnostics/vnets.json), [route tables](evidence/diagnostics/route-tables.json), [NICs](evidence/diagnostics/nics.json) | Overlap, no peerings, policies, subnet associations and NIC metadata |
| [VM metadata](evidence/diagnostics/vm-metadata.json), [inventory](evidence/diagnostics/inventory.json) | Region, image/SKU/security and resource types; no deployed LB/VPN shortcut |
| [Spoke A effective routes](evidence/diagnostics/effective-routes-spoke-a.json), [spoke B](evidence/diagnostics/effective-routes-spoke-b.json), [hub](evidence/diagnostics/effective-routes-hub.json) | Azure VM NIC fabric-route view, including PE /32 and RFC1918 discard |
| [Hub effective NSG](evidence/diagnostics/effective-nsg-hub.json), [A](evidence/diagnostics/effective-nsg-spoke-a.json), [B](evidence/diagnostics/effective-nsg-spoke-b.json) | Workload security configuration, not proof of PE network-policy support |
| [DNS records](evidence/diagnostics/dns-records.json), [links](evidence/diagnostics/dns-links.json) | The same private name/address is scoped into both isolated spokes |
| [Guest A](evidence/diagnostics/guest-spoke-a.json), [guest B](evidence/diagnostics/guest-spoke-b.json) | Linux routes/rules/addresses, DNS, HTTP, tcpdump, five mtr modes, OS/load/memory/MTU and installation output |
| [Provider start](evidence/diagnostics/guest-hub-start.json), [finish](evidence/diagnostics/guest-hub-finish.json), [closure](evidence/diagnostics/guest-hub-closure.json) | Local health; A packet sample; B application journal; stopped capture and final hub health |
| [Managed PE A error](evidence/diagnostics/effective-routes-managed-pe-a.stderr.txt), [PE B error](evidence/diagnostics/effective-routes-managed-pe-b.stderr.txt), [PLS error](evidence/diagnostics/effective-routes-managed-pls-hub.stderr.txt) | Effective-route API rejects managed NICs not attached to a running VM |
| [Metric definitions](evidence/diagnostics/pls-metric-definitions.json) | Available metric names, not observed metric values |
| [Transport-limit response](evidence/diagnostics/guest-output-limit.json) | Why Azure provisioning status alone did not establish complete guest evidence |

The earlier baseline control-plane snapshot preceded its guest probes. A's baseline traffic ran around 10:49 UTC; B's around 11:07-11:08 UTC, after the approved collection recovery. Baseline verification completed at 11:10 UTC. No routes, approvals or PLS destination changed during that earlier collection.

D3 is a distinct later run: A's requests/traces ran around 11:39 UTC and B's around 11:40 UTC. The routed verdict was recorded at 11:41 UTC, with restore verified at 11:44 UTC. Only this run installed the explicit client UDRs and temporary secondary IP. The PLS destination, app and PE policies were not changed.

The earlier provider packet sample used Linux `any`, including duplicate interface observations. D3 instead used `eth0`, capped at 64 inbound provider SYNs (A, including some mtr probes), and 16 client SYNs per real destination. Neither is a complete PCAP archive; B's D3 destination proof comes from its complete server-generated socket responses and client SYNs, not an uncaptured B provider stream.

The two large D3 client reports were recovered through the normal bounded two-part transport and verified by complete length and SHA-256. Public summary hashes identify actual sanitized file bytes, not original private reports or compressed transport.

Raw Azure stdout/stderr and original resource/connection identities remain in the lab's ignored control directory. Public copies replace subscription/resource GUIDs, assigned public IPs and local home paths. Generic Azure route prefixes are retained because they are part of the routing evidence.

## Diagram sources

| Figure | Rendered | Editable |
|---|---|---|
| Measured topology | [PNG](diagrams/pls-overlap-topology.png), [SVG](diagrams/pls-overlap-topology.svg) | [draw.io](diagrams/pls-overlap-topology.drawio), [Excalidraw](diagrams/pls-overlap-topology.excalidraw) |
| Address transformations | [PNG](diagrams/pls-packet-transformations.png), [SVG](diagrams/pls-packet-transformations.svg) | [draw.io](diagrams/pls-packet-transformations.drawio), [Excalidraw](diagrams/pls-packet-transformations.excalidraw) |

The topology represents the temporary D3 state and explicitly shows one NIC with two IP configurations, not two backend machines. The packet figure takes source/NAT ports from A's actual recorded responses. Icons are Microsoft's Azure architecture assets distributed in the [draw.io Azure library](https://github.com/jgraph/drawio/tree/dev/src/main/webapp/img/lib/azure2); exact source URLs are preserved in [icon sources](diagrams/icons/sources.json). Every icon fits the same 64-pixel footprint without changing its native aspect ratio.

## Official documentation

Checked 2026-12-03:

- [Private Link service Direct Connect](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect): preview support/limitations, static target, NAT configuration count, forwarding metadata caveat and hourly charge.
- [Private Link service overview](https://learn.microsoft.com/en-us/azure/private-link/private-link-service-overview): conventional service model, source NAT, approval and PROXY v2 concepts. General PLS capabilities are not automatically Direct Connect lab results.
- [Azure virtual network traffic routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview): route selection, system discard routes and UDR semantics.
- [Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview): connectivity, gateway transit, security and traffic pricing model.
- [Peering requirements and constraints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering#requirements-and-constraints): address-space constraints.
- [Azure Private Link pricing](https://azure.microsoft.com/pricing/details/private-link/): current pricing context; the Direct Connect page identifies its specific resource-hour charge and meter.

## Editorial gates before publication

Keep the measured boundary: explicit `/16`, one region, two IPs on one NIC, sequential overlapping clients and TCP 8080. Do not extrapolate D3 into cross-NIC/VPN/default-only/UDP support, label five-cycle mtr timing as a peering benchmark, treat earlier empty hop output as zero loss, or present the planning allowance as the actual bill. A positive preview observation is not a product support/SLA statement.

Publication remains a separate user decision. Resources remain live by explicit instruction; this draft does not authorize teardown.
