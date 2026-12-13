# Robo Vai Network - Viva Questions and Answers

Short answers based on what was actually built in this project.

**1. Why VLANs?**
They split the broadcast domain by department (Admin, HR, Finance, IT, Sales, Servers, Guest, branches, owner), improve security and let ACLs control who talks to whom.

**2. How do VLANs talk to each other at HQ?**
Through SVIs on the Layer 3 switch `CORE-SW` (`ip routing`). At the branches the router uses router-on-a-stick (sub-interfaces with 802.1Q).

**3. Why EtherChannel between HQ-SW1 and HQ-SW2?**
Two physical links (Fa0/23-24) are bundled with LACP into Po1 for more bandwidth and redundancy; spanning tree sees one logical link.

**4. Why Rapid-PVST and who is root?**
Rapid-PVST converges faster than classic STP. CORE-SW is the root bridge so the traffic path is predictable.

**5. Which routing protocols did you use and why?**
OSPF at HQ (CORE-SW, HQ-R1, HQ-R2), RIPv2 to Mymensingh, EIGRP AS 100 to Rajshahi, a static route to the Owner office. The task asked for several protocols; HQ-R1 is the ASBR that redistributes between them.

**6. What is redistribution and what did you do?**
Sharing routes learned from one protocol into another. On HQ-R1 OSPF, RIP, EIGRP and static routes are redistributed into each other, and `default-information originate` advertises the default route.

**7. How does a PC in another VLAN get an IP if the DHCP server is only at HQ?**
`ip helper-address 192.168.0.194` on the SVIs and branch sub-interfaces forwards DHCP broadcasts to the server as unicast.

**8. What is NAT/PAT here?**
Private 192.168.x.x addresses are translated to the HQ router's uplink address with `overload` (PAT) and again on FW-R's outside interface (192.168.251.2). Inside interfaces: LAN and WAN links; outside: Gi0/0 towards FW-R/ISP. The INTERNET-SERVER ping proves it.

**9. How does HSRP work in your design?**
HQ-R1 (priority 110) and HQ-R2 (100) share virtual IP 192.168.250.1; CORE-SW's default route points at it. When HQ-R1's interface was shut, HQ-R2 became Active and internet pings continued; with preempt HQ-R1 took over again.

**10. What could not be done in Packet Tracer?**
HSRP `track` and HSRP version 2 are not supported in PT 6.2, so ISP-link failure tracking was not configured. PT 6.2 Student also has no ASA, zone-based firewall, CBAC or reflexive ACLs.

**10a. Do you have a firewall?**
Yes, `FW-R`, a router placed between ISP-R6 and HQ-R1/HQ-R2 acting as a perimeter packet-filtering firewall. ACL `OUTSIDE-IN` on its internet side allows only returning traffic (TCP established, ICMP echo-reply/unreachable, DNS replies) and denies everything else; it also does PAT. Proof: INTERNET-SERVER can ping ISP-R6 but gets "Destination host unreachable" for FW-R's outside address, while inside PCs still reach the internet. Honest limit: it is not a stateful ASA firewall; a real design would use an ASA (or NGFW), and redundancy for the firewall.

**11. What does the owner-office ACL do?**
`TO-OWNER` (HQ-R1 Gi0/2 out) lets only HQ-Admin, the server farm and returning internet traffic reach the owner network.

**12. What do the branch ACLs do?**
`FROM-MYM` / `FROM-RAJ` (serial interfaces, in) let branch admins reach HQ-Admin and the other branch admin; other branch PCs may reach only the server farm and the internet; everything else inside 192.168.0.0/21 is denied.

**13. How is HR restricted?**
`HR-IN` on CORE-SW VLAN 20 denies HR to Admin, Finance and Owner, then permits the rest (servers, internet). A deny for Admin was added later after testing showed it was missing.

**14. How is guest Wi-Fi isolated?**
`GUEST-IN` on VLAN 70 permits DHCP and DNS, denies the company range 192.168.0.0/21, and permits the rest (internet).

**15. What is port security and what did you set?**
It limits MAC addresses per access port: max 2, sticky learning, violation `restrict` (drops the frames and logs, port stays up). Unused ports are shut down.

**16. How is device management secured?**
Login banner, `enable secret`, console password, local user with SSH v2 (RSA 1024), Telnet disabled on VTY, and a standard ACL allowing SSH only from the HQ-IT subnet 192.168.0.128/28. Tested: ADMIN-PC1 refused, IT-PC1 logged in.

**17. Why is the ACL order important?**
ACLs are read top-down and stop at the first match; there is an implicit deny at the end. That is why a new deny had to be inserted with sequence number 5, above `permit ip any any`.

**18. How is wireless secured?**
Three APs with WPA2-PSK and AES, separate SSIDs per site. Guest Wi-Fi lands in VLAN 70 so the guest ACL applies.

**19. Tell me one troubleshooting example.**
FIN-PC1 got "DHCP request failed". `show ip interface vlan 30` showed `Helper address is not set`; re-adding `ip helper-address 192.168.0.194` fixed it.

**20. What would you improve with real equipment?**
HSRP tracking, a real ISP with BGP and public addressing, SSH/management VLAN on all switches, 802.1X or RADIUS, and syslog/NTP/SNMP monitoring.
