# INC-DC-002 · Portal unavailable by hostname

**Resolved** · Simulated P2 incident · January 1, 2027 · Tony Weeks

DC-PC01 could open the portal at `http://10.10.10.13` while `http://www.weeks.test` failed. Direct access showed the web application could still serve the page.

## Isolation and repair

1. I disabled DNS on DC-SRV01 to simulate the failure. I left the web server running.
2. On [DC-PC01](evidence/client.png), I verified that DHCP had supplied the intended DNS address, 10.10.10.11. A ping to the web server received four replies. The [hostname ping failed and nslookup timed out](evidence/timeout.png) after 15 seconds.
3. I [loaded the portal by IP](evidence/direct.webp) to check HTTP independently of DNS. That narrowed the failure to name resolution. A lookup timeout alone would not identify the cause.
4. I re-enabled **Services → DNS** on DC-SRV01. The existing A record and client settings required no changes.

## Recovery checks on DC-PC01

| Test | During the outage | After repair |
|---|---|---|
| `nslookup www.weeks.test` | No reply from 10.10.10.11 | 10.10.10.11 returned 10.10.10.13 |
| `ping www.weeks.test` | Host could not be found | Four replies, zero loss |
| `http://www.weeks.test` | Failed by name | [Operations portal loaded](evidence/portal.webp) |

![Successful DNS lookup and four replies by hostname](evidence/recovery.png)

**Closure decision** — The client could resolve the name and use the affected application again. The successful browser test completed the check that ping alone could not provide.
