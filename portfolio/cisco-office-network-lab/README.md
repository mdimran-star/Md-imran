# Office Network Infrastructure Lab

A proposed Cisco Packet Tracer lab for junior network support roles. Build and verify before claiming completion.

## Scenario
A small office has HR, IT and Sales departments, each in a separate VLAN, with a router providing inter-VLAN routing and DHCP.

## Equipment
One Cisco 2911 router, one Cisco 2960 switch, and six PCs. Connect router G0/0 to switch G0/1. Connect two PCs per department to Fa0/1 through Fa0/6.

## Address plan
| Department | VLAN | Network | Gateway | Switch ports |
|---|---|---|---|---|
| HR | 10 | 192.168.10.0/24 | 192.168.10.1 | Fa0/1-2 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 | Fa0/3-4 |
| Sales | 30 | 192.168.30.0/24 | 192.168.30.1 | Fa0/5-6 |

## Build
1. Place and connect the devices as above.
2. Enter the commands from `switch.txt` and `router.txt` in their respective CLI. Adjust interface names if needed.
3. On each PC, open Desktop > IP Configuration > DHCP.
4. Verify addresses and gateways, then ping the gateway and a PC in another VLAN.
5. Save the Packet Tracer project as `office-network.pkt` and save device configurations.

## Verification
Use `show vlan brief` and `show interfaces trunk` on the switch, and `show ip interface brief` and `show ip dhcp binding` on the router. Record actual results in `verification.md` and capture topology and ping screenshots.

## Status
Lab plan and configuration drafts only. Packet Tracer simulation and verification pending. Add the completed .pkt file and screenshots after testing.
