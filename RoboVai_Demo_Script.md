# Robo Vai Network - Viva Demo Script

Run in this order. Open `RoboVai_Network.pkt`, wait about 1 minute, then on each PC you use run `ipconfig /renew` first. The first ping may time out (ARP); that is normal.

## 1. Message pass (ping / PDU)
| Show | From | Command | Expected |
|---|---|---|---|
| Same-office | ADMIN-PC1 | `ping 192.168.0.161` | reply |
| Different VLAN | ADMIN-PC1 | `ping 192.168.0.196` | reply |
| Branch | ADMIN-PC1 | `ping 192.168.3.2` | reply |
| Internet (NAT) | ADMIN-PC1 | `ping 203.0.113.10` | reply (goes through FW-R) |
| Firewall allows ISP | INTERNET-SERVER cmd | `ping 192.168.251.1` | reply |
| Firewall blocks outsider | INTERNET-SERVER cmd | `ping 192.168.251.2` | Destination host unreachable (ACL `OUTSIDE-IN`) |

Packet path: use Simulation mode, the "Add simple PDU" (closed envelope) tool, click source then destination, then press Auto Capture / Play.

## 2. Web page
On any PC: Desktop > Web Browser > `www.robovai.com` > Go.
Expected: "Welcome to Robo Vai Company". This also proves DNS (name to 192.168.0.196) and HTTP.

## 3. Email (SMTP + POP3)
Mail server is `mail.robovai.com` (192.168.0.197). All demo passwords are `Robovai@123`.
1. PC > Desktop > Email > Configure Mail.
2. Your Name: any; Email Address: e.g. `admin@robovai.com`; Incoming and Outgoing Mail Server: `mail.robovai.com`; User Name: `admin`; Password: `Robovai@123`; Save.
3. Compose: To `hr@robovai.com`, any subject and body, Send.
4. On another PC configure `hr` the same way (user `hr`), press Receive. The message should appear.
Users: owner, admin, hr, finance, it, sales, mymensingh, rajshahi (@robovai.com).

## 4. DHCP
On a PC: `ipconfig /renew` shows IP, gateway and DNS 192.168.0.195 (server DHCP 192.168.0.194, relay on the SVIs).

## 5. Security features
| Feature | How to show | Expected |
|---|---|---|
| ACL: HR blocked | HR-PC1 `ping 192.168.0.162` | Destination host unreachable |
| ACL: HR to server | HR-PC1 `ping 192.168.0.196` | reply |
| ACL: Guest | GUEST-LAPTOP `ping 192.168.0.162` | not reachable; `ping 203.0.113.10` works |
| ACL: Owner | IT-PC1 `ping 192.168.4.2` | blocked; ADMIN-PC1 to 192.168.4.2 works |
| SSH + management ACL | IT-PC1 `ssh -l admin 192.168.0.129` (CORE-SW, VLAN 40 gateway) | banner, then password prompt (`Robovai@123`) |
| SSH refused | ADMIN-PC1 `ssh -l admin 192.168.0.161` | Connection refused by remote host |
| Port security | any access switch CLI: `show port-security` | Restrict, max 2 |

## 6. Network features (show in CLI, enable first)
| Feature | Device | Command |
|---|---|---|
| VLANs | HQ-SW1 | `show vlan brief` |
| EtherChannel | HQ-SW1 | `show etherchannel summary` (Po1 SU, Fa0/23-24 P) |
| Spanning tree | CORE-SW | `show spanning-tree summary` |
| Routing | HQ-R1 | `show ip route` (O, R, D, S routes) |
| NAT | HQ-R1 | `show ip nat translations` |
| HSRP | HQ-R1 / HQ-R2 | `show standby brief` |
| ACLs | HQ-R1 | `show access-lists` |

## 7. HSRP failover
1. ADMIN-PC1 `ping 203.0.113.10 -t` (keep running).
2. HQ-R1: `conf t`, `int g0/1`, `shutdown`. HQ-R2 becomes Active, ping continues.
3. `no shutdown` to restore; HQ-R1 takes over again (preempt).

## 8. Wireless
GUEST-LAPTOP, BA-LAPTOP and BB-LAPTOP are connected to ROBOVAI-GUEST / BRANCH-A / BRANCH-B (WPA2). Show `ipconfig` on a laptop and a ping to 203.0.113.10.

## Not fully tested (say this honestly if asked)
- Email was set up earlier but not re-tested after the ACLs were added.
- Port-security violation with a rogue device was not tested.
- HSRP interface tracking is not available in Packet Tracer 6.2.
