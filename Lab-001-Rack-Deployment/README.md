# Lab 001 · Data center rack deployment and connectivity

Tony Weeks | Cisco Packet Tracer | January 1, 2027

I built a single-subnet lab with a Cisco 2911 router, a 2960 switch, four servers and an administration PC. I tested local connectivity, simulated an outage on one server port and verified recovery from the PC.

[Download the Packet Tracer project](Lab-001-Data-Center-Rack-Deployment.pkt) · [View the incident record](INC-DC-001.md)

![Lab topology with all links green](evidence/topology.webp)

## Rack and cable map

The [rack view](evidence/rack.webp) shows the power distribution device above DC-R1, DC-S1 and four servers. DC-ADMIN01 sits outside the rack. The [switch configuration](evidence/ports.png) records the port assignments.

| Device | DC-S1 port or interface | IPv4 address |
|---|---|---|
| DC-R1 G0/0 | G0/1 | 10.10.10.1 |
| DC-S1 management | VLAN 1 | 10.10.10.2 |
| DC-SRV01 | Fa0/1 | 10.10.10.11 |
| DC-SRV02 | Fa0/2 | 10.10.10.12 |
| DC-SRV03 | Fa0/3 | 10.10.10.13 |
| DC-SRV04 | Fa0/4 | 10.10.10.14 |
| DC-ADMIN01 | Fa0/24 | 10.10.10.100 |

Addressing plan — 10.10.10.0/24 with mask 255.255.255.0 and gateway 10.10.10.1.

## Acceptance tests

From [DC-ADMIN01](evidence/admin.png), the router answered 4/4 pings. [All four servers](evidence/baseline.png) answered 4/4 each. The switch answered 3/4 on the first attempt and [4/4 on retest](evidence/switch.png). The cause of the missed reply was undetermined.

## Incident INC-DC-001 · Resolved

I disabled Fa0/3 and isolated the failure by comparing DC-SRV03 with two reachable neighbors. After the port came back up, the server again answered 4/4 pings. See the [incident record](INC-DC-001.md) for evidence and recovery steps.

These tests establish local IP reachability. Application availability and routing beyond the subnet remain untested.
