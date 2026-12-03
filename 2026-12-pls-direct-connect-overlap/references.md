# Evidence and references

Status: unpublished draft, 2026-12-03. No PE-next-hop or VPN result is implied.

## Evidence provenance

The source is the dedicated `pls-direct-connect-overlap` lab in the local `erjosito/net-lab-builder` worktree. This post includes self-contained sanitized copies; it does not depend on an unpublished lab branch URL.

| Evidence | What it establishes |
|---|---|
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

The control-plane snapshot preceded the guest probes. A's diagnostic traffic ran around 10:49 UTC; B's around 11:07-11:08 UTC, after the approved collection recovery. Final guest verification completed at 11:10 UTC. No routes, approvals or PLS destination changed between these phases.

The provider capture is bounded packet-header/application-request sampling, not a complete PCAP archive. It includes duplicate observations from Linux `any` capture. B's provider evidence is its application journal, not a second provider packet capture. Private guest reports were reassembled with a verified length and SHA-256 before sanitization. The diagnostic summary hashes identify the sanitized file bytes, not the original private reports.

Raw Azure stdout/stderr and original resource/connection identities remain in the lab's ignored control directory. Public copies replace subscription/resource GUIDs, assigned public IPs and local home paths. Generic Azure route prefixes are retained because they are part of the routing evidence.

## Official documentation

Checked 2026-12-03:

- [Private Link service Direct Connect](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect): preview support/limitations, static target, NAT configuration count, forwarding metadata caveat and hourly charge.
- [Private Link service overview](https://learn.microsoft.com/en-us/azure/private-link/private-link-service-overview): conventional service model, source NAT, approval and PROXY v2 concepts. General PLS capabilities are not automatically Direct Connect lab results.
- [Azure virtual network traffic routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview): route selection, system discard routes and UDR semantics.
- [Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview): connectivity, gateway transit, security and traffic pricing model.
- [Peering requirements and constraints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering#requirements-and-constraints): address-space constraints.
- [Azure Private Link pricing](https://azure.microsoft.com/pricing/details/private-link/): current pricing context; the Direct Connect page identifies its specific resource-hour charge and meter.

## Editorial gates before publication

Either finish the missing experiments or retain the initial-findings framing. In particular, do not turn the PE-next-hop hypothesis into a success/unsupported verdict, label mtr timing as a peering benchmark, treat empty hop output as zero loss, or present the planning allowance as the actual bill.

Publication remains a separate user decision. Resources remain live by explicit instruction; this draft does not authorize teardown.
