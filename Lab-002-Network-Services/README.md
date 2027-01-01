# Lab 002 · DNS, DHCP and web services

Tony Weeks · Cisco Packet Tracer · January 1, 2027

I added two DHCP clients to the [Lab 001 network](../Lab-001-Rack-Deployment/), deployed an internal web portal and tested what would happen if its DNS server stopped answering. Both clients received leases. After the simulated outage, DC-PC01 resolved the portal name, received four of four ping replies and loaded the site.

[Download the Packet Tracer project](Lab-002-Server-Deployment-Network-Services.pkt) · [Follow the packets](Packets.md) · [Review the incident](INC-DC-002.md)

![DC-S1 connects the router, four servers, two clients and an administration PC](evidence/topology.webp)

## Deployment record

The LAN uses 10.10.10.0/24. I kept the infrastructure addresses outside the [DHCP pool](evidence/pool.webp). Its 50 addresses run from 10.10.10.150 through 10.10.10.199.

| Device | DC-S1 port | IPv4 address | Role |
|---|---|---|---|
| DC-R1 | G0/1 | 10.10.10.1 | Default gateway |
| DC-S1 | VLAN 1 | 10.10.10.2 | Switch management |
| DC-SRV01 | Fa0/1 | 10.10.10.11 | DNS |
| DC-SRV02 | Fa0/2 | 10.10.10.12 | DHCP |
| DC-SRV03 | Fa0/3 | 10.10.10.13 | HTTP and HTTPS |
| DC-SRV04 | Fa0/4 | 10.10.10.14 | Reserved for the next lab |
| DC-PC01 | Fa0/5 | 10.10.10.150 | Incident test client |
| DC-PC02 | Fa0/6 | 10.10.10.151 | Packet capture client |
| DC-ADMIN01 | Fa0/24 | 10.10.10.100 | Administration |

I [labeled the two new switch ports](evidence/ports.png) and [configured four DNS A records](evidence/dns.webp). The ftp.weeks.test record reserves a name for Lab 003. FTP testing is outside this lab.

## Repeat the acceptance checks

1. Open the project in Packet Tracer. On each PC, run `ipconfig /all`. Check for a /24 lease, gateway 10.10.10.1 and DNS server 10.10.10.11. The [PC01](evidence/client.png) and [PC02](evidence/lease.png) addresses above reflect the captured leases.
2. Run `nslookup www.weeks.test`. Expect 10.10.10.13. Run `ping www.weeks.test` and check for replies from that address.
3. In the simulated browser, open `http://www.weeks.test` and `https://www.weeks.test`. Both displayed the Weeks Data Center portal in the [HTTP](evidence/portal.webp) and [HTTPS](evidence/https.webp) tests.
4. To repeat the outage, use a copy of the project and follow [INC-DC-002](INC-DC-002.md). Leave DNS enabled after testing.
