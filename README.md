# Campus & Branch Network (Packet Tracer)

Two-site university network (main campus with three buildings, plus a branch campus), built from a course brief. Each department has its own VLAN and subnet, gateways are redundant, and DHCP is served centrally.

![Overview](images/overview-no-int.png)

## Project brief
A university network built from a course brief:

**Main campus**
- **Building A:** administrative offices (Management, HR, Finance) and the Faculty of Business
- **Building B:** Faculty of Engineering and Computing, Faculty of Art and Design
- **Building C:** student labs and the IT department, which hosts the university web server and the DHCP server
- **External email server** hosted in the cloud

**Branch campus**
- Faculty of Health and Sciences, with staff and student labs on separate floors

Each department is on its own VLAN and subnet.

## What I implemented
1. Hierarchical network design (access, core, routers) in Cisco Packet Tracer
2. 10 VLANs with ports assigned per department, and subnetting for each
3. Inter-VLAN routing with SVIs on L3 core switches (two at the main campus, two at the branch)
4. HSRP gateway redundancy, with VLANs split between the two switches at each site for load balancing
5. Rapid-PVST, with the STP root aligned to the HSRP active switch for each VLAN
6. OSPF (area 0) between all routers and L3 switches, with manual router IDs
7. Central DHCP server in the IT department, reaching every VLAN through `ip helper-address`
8. Port security (sticky MAC) on the access switch [state which switches]
9. Host configuration and end-to-end connectivity testing

## Topology
Detailed views:
- [Overview with interface names](images/overview.png)
- [Main campus](images/main-campus.png)
- [Branch campus](images/branch.png)
- [Routers and /30 links](images/routers.png)

## Addressing

### VLANs
Each VLAN has a virtual gateway (HSRP) at **.1**. The physical SVI addresses are **.253** (primary switch) and **.254** (secondary switch).

| VLAN | Department | Subnet | Virtual gateway | HSRP active / STP root |
|---|---|---|---|---|
| 10 | Management | 192.168.1.0/24 | 192.168.1.1 | Main core 1 |
| 20 | HR | 192.168.2.0/24 | 192.168.2.1 | Main core 1 |
| 30 | Finance | 192.168.3.0/24 | 192.168.3.1 | Main core 1 |
| 40 | Business Faculty | 192.168.4.0/24 | 192.168.4.1 | Main core 1 |
| 50 | Engineering | 192.168.5.0/24 | 192.168.5.1 | Main core 2 |
| 60 | Art | 192.168.6.0/24 | 192.168.6.1 | Main core 2 |
| 70 | Students' Labs | 192.168.7.0/24 | 192.168.7.1 | Main core 2 |
| 80 | IT Department | 192.168.8.0/24 | 192.168.8.1 | Main core 2 |
| 90 | Staff Labs (branch) | 192.168.9.0/24 | 192.168.9.1 | Branch core 1 |
| 100 | Student Labs (branch) | 192.168.10.0/24 | 192.168.10.1 | Branch core 2 |

### Point-to-point links (/30)
| Link | Subnet | Addresses |
|---|---|---|
| Main router ↔ Main core 1 | 10.10.10.8/30 | .9 / .10 |
| Main router ↔ Main core 2 | 10.10.10.4/30 | .5 / .6 |
| Main router ↔ Branch router | 10.10.10.12/30 | .13 / .14 |
| Main router ↔ Cloud router | 10.10.10.16/30 | .18 / .17 |
| Cloud router ↔ Email server | 20.0.0.0/30 | .1 on the router |
| Branch router ↔ Branch core 1 | 11.10.10.4/30 | .5 / .6 |
| Branch router ↔ Branch core 2 | 11.10.10.8/30 | .9 / .10 |

### Servers
- DHCP server: 192.168.8.200 (IT Department, VLAN 80)

## Routing
OSPF process 1, area 0, on every router and L3 switch. Router IDs are set manually.

| Router ID | Device |
|---|---|
| 1.1.1.1 | Main campus router |
| 2.2.2.2 | Branch router |
| 3.3.3.3 | Main core 1 |
| 4.4.4.4 | Main core 2 |
| 5.5.5.5 | Branch core 1 |
| 6.6.6.6 | Branch core 2 |
| 7.7.7.7 | Cloud router |

The cloud router also advertises the link toward the email server, so the campus reaches it through OSPF.

## Design decisions
- **HSRP on a pair of L3 switches per site:** if one switch fails, the other becomes the gateway for its VLANs automatically.
- **VLANs split between the two switches:** each switch is the active gateway for half of the VLANs, so both carry traffic instead of one sitting idle.
- **STP root aligned with the HSRP active switch:** the root bridge and the gateway for each VLAN are the same switch, so traffic doesn't take an extra hop across the link between them. STP priorities are 24576 for the primary switch and 28672 for the secondary.
- **Rapid-PVST:** converges in seconds, compared with roughly 30-50 seconds for classic STP.
- **/30 links between routers and L3 switches:** two usable addresses per link, nothing wasted.
- **OSPF:** scales better than RIP (no 15-hop limit) and converges faster.
- **Central DHCP with relay:** one server for every VLAN, with `ip helper-address` on each SVI converting broadcasts into unicast requests to the server.

## Problems found and fixed
1. **No DHCP relay on main core 2.** Only core 1 had `ip helper-address`, so DHCP would have stopped working for new or renewing clients if core 1 failed, even though core 2 would take over as gateway. Fixed by adding `ip helper-address 192.168.8.200` on all eight VLAN interfaces of core 2. Verified with `show running-config | section helper`.

## Verification

**HSRP roles on all four L3 switches** (`show standby brief`): each switch is Active for its own VLANs, and each shows its peer's address.

![show standby brief](images/verify-standby.png)

**Routing tables** (`show ip route` on the main, branch, and cloud routers): OSPF routes for every VLAN and link subnet, with equal-cost paths from the main router to the main campus VLANs.

![show ip route](images/verify-routes.png)

**Branch to main campus:** a branch PC (PC17) reaching the DHCP server, the web server, and the external email server.

![Branch PC connectivity](images/verify-ping.png)

**Central DHCP server:** one pool per VLAN, each with the HSRP virtual IP as its default gateway.

![DHCP server pools](images/dhcp-server.png)

**DHCP clients:** devices in different VLANs set to DHCP (not static), each holding an address from its own pool and the HSRP virtual IP as its default gateway.

![DHCP client leases](images/verify-dhcp-leases.png)

**Email across sites:** a message sent from a branch PC (PC17) delivered to a main campus PC (PC0) through the external mail server (SMTP/POP3).

![Email from branch to main campus](images/verify-email.png)

**Email server services:** SMTP and POP3 on, one mailbox per PC.

![Email server](images/email-server.png)

## Known limitations
- **HSRP preempt is not enabled on main core 1 (VLANs 10-40).** After a failover the gateway stays on core 2 until it is reset, even though core 1 is still the STP root, so traffic takes an extra hop. Preempt is enabled on VLANs 50-80 and at the branch.
- **No `passive-interface` in OSPF.** OSPF runs on every VLAN interface, so the two switches at each site form an unnecessary adjacency inside every VLAN. A production design would make the VLAN interfaces passive.
- **Device hardening is limited.** No SSH, no passwords and no enable secret on the devices; port security is only on the access switch(es) listed above.
- **Single router per site.** Losing the main router or the branch router splits the sites.
- **Parallel links between the paired switches** (Fa0/23-24) are not bundled into an EtherChannel, so STP blocks one of them. A bundle would use both links.
- **The "cloud" is simulated.** The email server sits behind an OSPF router with no NAT or internet connectivity.

## Files
- `university-campus.pkt`: the Packet Tracer file [use your real filename]
- `configs/`: running configs for each device
- `images/`: topology and verification screenshots
