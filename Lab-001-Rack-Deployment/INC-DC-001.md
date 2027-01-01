# INC-DC-001 · DC-SRV03 unreachable

**Resolved · Simulated incident · January 1, 2027 · Tony Weeks**

## Impact and diagnosis

DC-ADMIN01 received no replies from 10.10.10.13. DC-SRV02 and DC-SRV04 each returned four replies, narrowing the investigation to DC-SRV03 and its connection. The center link to DC-SRV03 turned red during the outage and returned to green after recovery.

| During the outage | After recovery |
|---|---|
| ![Fa0/3 down](evidence/failed.webp) | ![Fa0/3 restored](evidence/repaired.webp) |

![Failed ping to DC-SRV03 and successful neighbor checks](evidence/outage.png)

The switch log confirms the cause. The simulated shutdown on DC-S1 Fa0/3 placed the port in the administratively down state.

![Switch log showing the administrative shutdown](evidence/shutdown.png)

## Recovery procedure

On DC-S1, from privileged EXEC mode, restore only the affected interface.

```cisco
configure terminal
interface FastEthernet0/3
no shutdown
end
show ip interface brief
```

## Verification

The [switch status](evidence/restored.png) shows Fa0/3 up/up. From DC-ADMIN01, the command `ping 10.10.10.13` returned four of four replies with zero loss. The maximum round-trip time was 2 ms.

![Successful post-recovery ping](evidence/ping.png)

The incident is closed for network connectivity. A web service would require a separate application test.
