# Robo Vai Company - Troubleshooting Scenarios (Packet Tracer 6.2)

Each fault was injected into the live network, the symptom was observed, the fault was diagnosed from the CLI, fixed, and the fix was verified. The network was returned to its normal state afterwards.

## Fault 1 - Admin SVI shut down (CORE-SW)
- **Injected:** `interface vlan 10` -> `shutdown` on CORE-SW.
- **Symptom:** ADMIN-PC1 `ping 192.168.0.161` (its gateway): 4/4 `Request timed out`.
- **Diagnose:** `show interface vlan 10` -> `Vlan10 is administratively down, line protocol is down`.
- **Fix:** `interface vlan 10` -> `no shutdown`.
- **Verified:** `Vlan10 is up, line protocol is up`; ADMIN-PC1 to 192.168.0.161 replied (3/4, first packet ARP).

## Fault 2 - WAN serial link shut down (HQ-R1)
- **Injected:** `interface s0/0/0` -> `shutdown` on HQ-R1 (link to Mymensingh).
- **Symptom:** BA-ADMIN-PC1 `ping 192.168.0.196` (WEB-SERVER): `Reply from 192.168.2.1: Destination host unreachable` x4.
- **Diagnose:** `show ip interface brief` on HQ-R1 -> `Serial0/0/0 ... administratively down / down`.
- **Fix:** `interface s0/0/0` -> `no shutdown`.
- **Verified:** `Serial0/0/0 192.168.252.1 up / up`. (The branch ping was not repeated after this fix; only the interface state was re-checked.)

## Fault 3 - NAT outside interface removed (HQ-R1)
- **Injected:** `interface g0/0` -> `no ip nat outside` on HQ-R1.
- **Symptom:** ADMIN-PC1 `ping 203.0.113.10`: 4/4 `Request timed out` (internal ping to the gateway still worked).
- **Diagnose:** `show ip nat statistics` -> `Outside Interfaces:` empty.
- **Fix:** `interface g0/0` -> `ip nat outside`.
- **Verified:** `Outside Interfaces: GigabitEthernet0/0`; ADMIN-PC1 to 203.0.113.10 replied 4/4.

## Fault 4 - Access port in the wrong VLAN (HQ-SW1)
- **Injected:** `interface fa0/3` (HR-PC1) -> `switchport access vlan 10`.
- **Symptom:** after `ipconfig /renew`, HR-PC1 got 192.168.0.163 with gateway 192.168.0.161 (Admin subnet) instead of 192.168.0.178 / gateway 192.168.0.177.
- **Diagnose:** `show vlan brief` -> `Fa0/3` listed under `HQ-ADMIN`.
- **Fix:** `interface fa0/3` -> `switchport access vlan 20`.
- **Verified:** `show vlan brief` shows Fa0/3 under `HQ-HR`; after `ipconfig /renew` HR-PC1 = 192.168.0.178, gateway 192.168.0.177; ping to 192.168.0.196 replied 4/4.

## Fault 5 - DHCP relay removed (CORE-SW VLAN 30)
- **Injected:** `interface vlan 30` -> `no ip helper-address 192.168.0.194`.
- **Symptom:** FIN-PC1 `ipconfig /renew` -> `DHCP request failed`.
- **Diagnose:** `show ip interface vlan 30` -> `Helper address is not set`.
- **Fix:** `interface vlan 30` -> `ip helper-address 192.168.0.194`.
- **Verified:** `ipconfig /renew` on FIN-PC1 returned 192.168.0.146 / gateway 192.168.0.145 / DNS 192.168.0.195.

## General method (viva answer)
1. Ping the default gateway; then a server; then the internet. The first failing hop narrows the layer.
2. `show ip interface brief` for interface state, `show vlan brief` for VLAN membership.
3. `show ip route`, `show ip nat statistics`, `show access-lists` for L3 and policy issues.
4. Fix one thing, re-test from the same PC that showed the symptom.
