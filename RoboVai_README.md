# Robo Vai Company - Enterprise Network (Cisco Packet Tracer 6.2 Student)

University Computer Networking project. Fictional company **Robo Vai Company**: head office in Dhaka, two branches (Mymensingh, Rajshahi) and an owner office.

Project file: `RoboVai_Network.pkt` (open with Packet Tracer 6.2).
Companion files: `RoboVai_Test_Matrix.md`, `RoboVai_Troubleshooting.md`, `RoboVai_Viva_QA.md`.

> All passwords in this project are demonstration values only (`Robovai@123`, Wi-Fi keys below). Do not reuse them anywhere real.

## 1. Topology summary
- **Head Office (HQ):** `HQ-R1`, `HQ-R2` (HSRP pair), `CORE-SW` (Layer 3, 3560), `HQ-SW1`, `HQ-SW2` (2960, LACP EtherChannel Po1 between them), `SERVER-SW`, 10 PCs, `HQ-AP`, `GUEST-LAPTOP`.
- **Servers (VLAN 60):** DHCP `192.168.0.194`, DNS `.195`, WEB `.196`, MAIL `.197` (all `192.168.0.192/28`, gateway `.193`).
- **Mymensingh branch:** `Mymensingh Branch-R3` (hostname `BranchA-R3`), `BranchA-SW`, 6 PCs, `BranchA-AP`, `BA-LAPTOP`.
- **Rajshahi branch:** `Rajshahi Branch-R4` (hostname `BranchB-R4`), `BranchB-SW`, 6 PCs, `BranchB-AP`, `BB-LAPTOP`.
- **Owner office:** `Owner-R5`, `Owner-SW`, `OWNER-PC`, `OWNER-LAPTOP`.
- **Perimeter firewall:** `FW-R` (2911) sits between `ISP-R6` and `HQ-R1`/`HQ-R2`. It is an ACL-based packet-filtering firewall (Packet Tracer 6.2 has no ASA).
- **Internet simulation:** `ISP-R6`, `INTERNET-SERVER` `203.0.113.10`, `Cloud0` (decorative).
- Totals: 7 routers (6 + `FW-R`), 7 switches, 3 APs, 5 servers + INTERNET-SERVER, 23 PCs, 4 laptops.

## 2. VLAN and IP plan
| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | HQ-ADMIN | 192.168.0.160/28 | .161 |
| 20 | HQ-HR | 192.168.0.176/28 | .177 |
| 30 | HQ-FINANCE | 192.168.0.144/28 | .145 |
| 40 | HQ-IT | 192.168.0.128/28 | .129 |
| 50 | HQ-SALES | 192.168.0.0/27 | .1 |
| 60 | SERVER-FARM | 192.168.0.192/28 | .193 |
| 70 | GUEST-WIFI | 192.168.0.32/27 | .33 |
| 80 | MYM-ADMIN | 192.168.2.0/27 | .1 |
| 90 | MYM-SALES | 192.168.2.32/27 | .33 |
| 100 | MYM-SUPPORT | 192.168.2.64/27 | .65 |
| 110 | RAJ-ADMIN | 192.168.3.0/27 | .1 |
| 120 | RAJ-ACCOUNTS | 192.168.3.32/27 | .33 |
| 130 | RAJ-TECH | 192.168.3.64/27 | .65 |
| 140 | OWNER | 192.168.4.0/28 | .1 |
| 254 | HSRP-TRANSIT | 192.168.250.0/29 | VIP .1 (HQ-R1 .2, HQ-R2 .3, CORE-SW .4) |

WAN links: ISP-R6 to FW-R `192.168.251.0/30` (ISP .1, FW-R .2); FW-R to HQ-R1 `192.168.251.8/30` (FW-R .9, HQ-R1 .10); FW-R to HQ-R2 `192.168.251.12/30` (FW-R .13, HQ-R2 .14); HQ-R1 to Mymensingh `192.168.252.0/30` (serial); HQ-R1 to Rajshahi `192.168.253.0/30` (serial); HQ-R1 to Owner `192.168.254.0/30`. Internet `203.0.113.0/24`.

## 3. Technologies used
- **Layer 2:** VLANs, 802.1Q trunks, LACP EtherChannel (Po1), Rapid-PVST (CORE-SW root).
- **Layer 3:** SVIs on CORE-SW, router-on-a-stick at branches, **OSPF** (HQ area 0), **RIPv2** (Mymensingh), **EIGRP AS 100** (Rajshahi), static route (Owner), redistribution on HQ-R1, default routes to ISP.
- **Services:** DHCP server with relay (`ip helper-address`), DNS (`robovai.com`, `www`, `mail`, `dns`, `dhcp`), HTTP, SMTP/POP3 mail with 8 users.
- **NAT/PAT** on HQ-R1 and HQ-R2 (overload on the FW-R-facing interface) and a second PAT on FW-R towards the ISP.
- **Perimeter firewall (`FW-R`):** ACL `OUTSIDE-IN` on the internet-facing interface permits only reply traffic (TCP `established`, ICMP echo-reply/unreachable, DNS replies) and denies everything else, so nobody on the internet can start a connection into the company while inside users can still go out.
- **HSRP** between HQ-R1 (priority 110, preempt) and HQ-R2 (100), VIP 192.168.250.1.
- **Security:** extended ACLs (owner, branch, HR, guest), port security (max 2, restrict, sticky), SSH v2, login banner, `enable secret`, console password, VTY ACL (only HQ-IT 192.168.0.128/28), unused ports shut down.
- **Wireless:** WPA2-PSK (AES) on three APs.

## 4. Access control summary
- Owner can contact all internal PCs (HQ and both branches). Nobody except HQ-Admin can start contact with the owner network; other departments' answers to the owner are allowed (`echo-reply` / `established` rules). Everyone else must go through HQ-Admin, who forwards approved requests (this approval step is a company process, it cannot be enforced inside e-mail in Packet Tracer).
- HQ Sales (192.168.0.0/27) and Mymensingh Sales (192.168.2.32/27) can reach each other (rule `55` in `FROM-MYM` on HQ-R1). Tested both ways: BA-SALES-PC1 (.35) to SALES-PC1 (.2) 3/4 (first ARP lost) and SALES-PC1 to BA-SALES-PC1 4/4. Rajshahi has no Sales department, so nothing was added there.
- HQ Finance (192.168.0.144/28) and Rajshahi Accounts (192.168.3.32/27) can reach each other (rule `55` in `FROM-RAJ`). HQ IT (192.168.0.128/28) and Mymensingh Support (192.168.2.64/27) can reach each other (rule `56` in `FROM-MYM`). Tested: BB-ACCOUNTS-PC1 to FIN-PC1 3/4, SUPPORT-PC1 to IT-PC1 3/4 (first ARP lost).
- Branch Admin (Mymensingh 192.168.2.0/27, Rajshahi 192.168.3.0/27) can reach the Owner network (rules `45` in `FROM-MYM`/`FROM-RAJ`, `15`/`16` in `TO-OWNER`). Tested: BA-ADMIN-PC1 to OWNER-PC 4/4, BB-ADMIN-PC1 to OWNER-PC 3/4; BB-ACCOUNTS-PC1 and SUPPORT-PC1 to OWNER-PC stay blocked.
- Branch admins reach HQ-Admin and the other branch's admin; other branch PCs reach only the server farm and the internet.
- HR cannot reach Finance, HQ-Admin or the owner network.
- Guest Wi-Fi gets DHCP, DNS and internet only, nothing inside the company.
- SSH to routers/CORE-SW is accepted only from the HQ-IT subnet.

## 5. Demonstration credentials
| Item | Value |
|---|---|
| Console / enable / SSH user `admin` | `Robovai@123` |
| Mail users (`owner`, `admin`, `hr`, `finance`, `it`, `sales`, `mymensingh`, `rajshahi`@robovai.com) | `Robovai@123` |
| Wi-Fi `ROBOVAI-GUEST` | `RoboGuest123` |
| Wi-Fi `ROBOVAI-BRANCH-A` | `RoboBranchA123` |
| Wi-Fi `ROBOVAI-BRANCH-B` | `RoboBranchB123` |

## 6. Known limitations (Packet Tracer 6.2)
- HSRP interface tracking (`standby track`) and `standby version 2` are not available.
- No ASA firewall, zone-based firewall, CBAC (`ip inspect`) or reflexive ACL in this version, so `FW-R` filters with plain ACLs (not a true stateful firewall).
- `FW-R` is a single device; its failure would cut internet access (no firewall redundancy).
- OWNER-LAPTOP is wired (no wireless module).
- Port-security violation behaviour was configured but not tested with a rogue device.
- Access switches have no management IP, so they are configured by console only (no SSH).
- A stray text note remains on the diagram near HQ-SW1 (cosmetic).
- After reopening the `.pkt` file some PCs may need `ipconfig /renew` to get their DHCP lease again.

## 7. How to demonstrate
1. Open `RoboVai_Network.pkt` and wait about a minute for spanning-tree/OSPF to converge.
2. Follow `RoboVai_Test_Matrix.md` for the checks, and `RoboVai_Troubleshooting.md` for the fault demos.
