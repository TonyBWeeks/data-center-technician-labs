# Packet analysis · From a DHCP lease to an HTTP response

[Lab overview](README.md) · [DNS incident](INC-DC-002.md)

## How PC02 found the web server

| Observation | What the capture shows |
|---|---|
| DHCP | PC02 [broadcast a Discover](evidence/discover.webp) from UDP 68 to 67. DC-SRV02 [offered 10.10.10.151](evidence/offer.png). PC02 [sent a Request](evidence/request.png). The [server response](evidence/confirmation.webp) included DNS option 6. The [installed lease](evidence/lease.png) confirms the address and DNS settings. |
| DNS | The [query](evidence/query.png) went from 10.10.10.151 port 1025 to 10.10.10.11 port 53 over UDP. The [response](evidence/answer.webp) reversed the ports, retained transaction ID 0x2FA9 and returned one A record for 10.10.10.13. |
| ICMP and ARP | The [ping process](evidence/icmp.webp) selected 10.10.10.13 as the local destination. The [ARP request](evidence/arp.webp) used Ethernet broadcast FFFF.FFFF.FFFF and an unknown target MAC of 0000.0000.0000. The later HTTP frame shows the server MAC 00D0.FFBD.3409. |

## TCP handshake

PC02 used client port 1028 to connect to DC-SRV03 on TCP port 80. Each SYN consumed one sequence position in its own direction.

| Segment | Direction | SEQ | ACK field | TCP flags |
|---|---|---:|---:|---|
| [SYN](evidence/syn.webp) | PC02 → SRV03 | 0 | 0 | 0x02 |
| [SYN-ACK](evidence/syn-ack.webp) | SRV03 → PC02 | 0 | 1 | 0x12 |
| [ACK](evidence/ack.webp) | PC02 → SRV03 | 1 | 1 | 0x10 |

The IPv4 and TCP headers both contain flags. In the SYN-ACK capture, IPv4 flag 0x2 means Don't Fragment. The TCP field 0x12 identifies the two handshake flags.

## HTTP on a separate connection

The [HTTP request](evidence/http.png) used client port **1031**. The [response](evidence/reply.webp) returned from port 80 to 1031 with PSH and ACK set, a content length of 1,274 bytes and a close directive. The client port distinguishes this exchange from the handshake above.

The response shows ACK 111. The captured request has an IP length of 130 bytes, which leaves at most 90 bytes for TCP payload. That single frame does not explain the entire acknowledgment advance from 1 to 111. The captures do not establish why.

The browser displayed the [portal over HTTPS](evidence/https.webp) in a separate test. This verifies the simulated page load only.
