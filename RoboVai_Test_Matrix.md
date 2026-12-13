# Robo Vai Company - Test Matrix (Packet Tracer 6.2)

Only results that were actually observed in Packet Tracer are marked PASS/FAIL. Items not run are marked NOT TESTED.

## Connectivity and routing
| # | Test | Expected | Result |
|---|------|----------|--------|
| 1 | HQ-R1 ping ISP, Mymensingh, Rajshahi, Owner links | Reply | PASS |
| 2 | CORE-SW OSPF neighbours HQ-R1 and HQ-R2 | FULL | PASS |
| 3 | HQ-R1 RIP (Mymensingh) and EIGRP (Rajshahi) routes | Present | PASS |
| 4 | ADMIN-PC1 to BA-ADMIN, BB-ADMIN, OWNER-PC | Reply | PASS |
| 5 | ADMIN-PC1 to 203.0.113.10 (NAT/PAT) | Reply | PASS |
| 6 | BA-ADMIN-PC1 to 203.0.113.10 (NAT/PAT) | Reply | PASS |
| 7 | HSRP: HQ-R1 g0/1 shutdown, HQ-R2 becomes Active, internet still works | Failover | PASS |
| 8 | HSRP: HQ-R1 no shutdown, HQ-R1 Active again (preempt) | Preempt | PASS |

## Services
| # | Test | Expected | Result |
|---|------|----------|--------|
| 9 | DHCP: HQ, Mymensingh, Rajshahi, Owner PCs get address | Lease | PASS (FIN-PC1 and BB-TECH-PC1 needed `ipconfig /renew` after file reload) |
| 10 | DNS www.robovai.com / mail.robovai.com | Resolves | PASS |
| 11 | Web from BA-ADMIN-PC1 and BB-TECH-PC1 | Welcome page | PASS |
| 12 | Email ADMIN-PC1 to mymensingh@robovai.com, receive at BA-ADMIN-PC1 | Delivered | PASS |

## Security (ACL, guest, management)
| # | Test | Expected | Result |
|---|------|----------|--------|
| 13 | ADMIN-PC1 to OWNER-PC | Allow | PASS |
| 14 | OWNER-PC to ADMIN-PC1 | Allow | PASS |
| 15 | IT-PC1 to OWNER-PC | Block | PASS (blocked) |
| 16 | HR-PC1 to FIN-PC1 | Block | PASS (blocked) |
| 17 | HR-PC1 to WEB-SERVER | Allow | PASS |
| 18 | FIN-PC1 to ADMIN-PC1 and WEB-SERVER | Allow | PASS |
| 19 | BA-ADMIN-PC1 to ADMIN-PC1 and BB-ADMIN-PC1 | Allow | PASS |
| 20 | BA-ADMIN-PC1 to OWNER-PC | Block | PASS (blocked) |
| 21 | BA-SALES-PC1 to ADMIN-PC1 | Block | PASS (blocked) |
| 22 | BA-SALES-PC1 to WEB-SERVER | Allow | PASS |
| 23 | GUEST-LAPTOP to 203.0.113.10 | Allow | PASS |
| 24 | GUEST-LAPTOP to ADMIN-PC1 | Block | PASS (blocked) |
| 25 | SSH from ADMIN-PC1 to CORE-SW | Refused (not HQ-IT) | PASS (refused) |
| 26 | SSH from IT-PC1 to CORE-SW (192.168.0.129) | Login | PASS |

## Wireless
| # | Test | Result |
|---|------|--------|
| 27 | GUEST-LAPTOP DHCP 192.168.0.34 (VLAN 70) | PASS |
| 28 | BA-LAPTOP DHCP 192.168.2.3 | PASS |
| 29 | BB-LAPTOP DHCP 192.168.3.3; ping 192.168.0.196 and 203.0.113.10 | PASS |

## Port security and hardening
| # | Test | Result |
|---|------|--------|
| 30 | `show port-security` on 6 access switches (max 2, restrict, sticky) | PASS |
| 31 | `show ip ssh` on 6 routers and CORE-SW (SSH v2) | PASS |
| 32 | Violation test (plugging an unknown device into a secured port) | NOT TESTED |

## Perimeter firewall (FW-R) - tested 2026-12-14
| # | Test | Result |
|---|------|--------|
| 33 | FW-R pings ISP-R6 `192.168.251.1`, INTERNET-SERVER `203.0.113.10`, HQ-R1 `.10`, HQ-R2 `.14` | PASS (5/5, 5/5, 5/5, 4/5 first ARP) |
| 34 | ADMIN-PC1 (HQ) ping INTERNET-SERVER through FW-R | PASS 4/4 (TTL 124) |
| 35 | BA-ADMIN-PC1 (Mymensingh) ping INTERNET-SERVER | PASS 4/4 |
| 36 | HQ-R1 `g0/1` shut (HSRP failover): ADMIN-PC1 ping INTERNET-SERVER | PASS 4/4; `sh standby brief` showed Init, then Active after `no shutdown` |
| 37 | INTERNET-SERVER ping ISP-R6 `.1` (allowed) vs FW-R outside `192.168.251.2` (blocked by `OUTSIDE-IN`) | PASS: 4/4 vs Destination host unreachable |

## Known gaps and findings
1. **FIXED:** HR-PC1 could reach ADMIN-PC1 (4/4 replies) although the brief says HR must not reach HQ Admin directly. Added `5 deny ip 192.168.0.176 0.0.0.15 192.168.0.160 0.0.0.15` to HR-IN on CORE-SW. Re-test: HR-PC1 to ADMIN-PC1 = Destination host unreachable (blocked), HR-PC1 to WEB-SERVER = 4/4 PASS.
2. HSRP `standby track` and `standby version 2` are not supported in Packet Tracer 6.2, so ISP-link tracking was not configured.
3. OWNER-PC to 192.168.0.130 timed out; that address was assumed to be an IT host and was not confirmed, so the result is inconclusive.
4. Only a subset of the 23 PCs was tested individually.
5. Owner to HR/Finance/branch PCs works after adding reply-permit rules (echo-reply / established); new connections towards Owner stay blocked. Owner to HR-PC1, FIN-PC1, a Mymensingh PC, a Rajshahi PC and ADMIN-PC1 replied (3/4-4/4, first ARP lost). ACL effect on email beyond the HR to Admin mail test was not run.
6. FW-R is an ACL packet filter, not a stateful ASA; only INTERNET-SERVER to FW-R and ISP paths were tested from the outside.
