# Orbit - Enterprise Network & Security Lab (GNS3)

An enterprise network lab built in GNS3 for a fictional company, Orbit. One site, two simulated internet lines, and the full path from an access port to the firewall: VLANs and trunking, an EtherChannel core pair, HSRP gateways on router-on-a-stick, OSPF, a Windows Server domain, and a FortiGate HA pair with SD-WAN across two WAN lines.

The lab is built device by device: the four campus switches, then the two routers, then the server, then the firewalls with their two WAN switches, then a test of the whole network.

![The Orbit lab in GNS3](./gns3-project.jpg)

## Topology

| Device | Role | Platform |
| --- | --- | --- |
| ISP1 | Simulated internet line 1 (NAT node), 198.51.100.0/30 | GNS3 NAT |
| ISP2 | Simulated internet line 2 (NAT node), 203.0.113.0/30 | GNS3 NAT |
| SW-WAN1 | WAN segment 1: ISP1 and both firewalls | Cisco IOSvL2 17.15 |
| SW-WAN2 | WAN segment 2: ISP2 and both firewalls | Cisco IOSvL2 17.15 |
| FG-A | FortiGate HA primary | FortiGate-VM 7.0.5 |
| FG-B | FortiGate HA secondary | FortiGate-VM 7.0.5 |
| R1 | Gateway router: router-on-a-stick, HSRP active, OSPF | Cisco IOSv 15.2 |
| R2 | Gateway router: router-on-a-stick, HSRP standby, OSPF | Cisco IOSv 15.2 |
| CORE1 | Core switch: root bridge for every VLAN, EtherChannel Po1 | Cisco IOSvL2 17.15 |
| CORE2 | Core switch: EtherChannel Po1 | Cisco IOSvL2 17.15 |
| ACC1 | Access switch: SERV and PC1 to PC5 | Cisco IOSvL2 17.15 |
| ACC2 | Access switch: Client and PC6 to PC10 | Cisco IOSvL2 17.15 |
| SERV | Domain controller, DNS, file server, backup | Windows Server 2019 |
| Client | Windows client for policy and share tests | Windows 10 |
| PC1 to PC10 | Lightweight test hosts | VPCS |

Each access switch trunks to both cores, and the two cores are joined by a two-link EtherChannel. Both routers trunk to both cores, so every VLAN reaches both gateways. The firewalls sit on VLAN 99 next to the routers, and the heartbeat between FG-A and FG-B is a direct port4 to port4 cable on no switch.

## Addressing and VLANs

All internal networks come from 10.80.0.0/16. Each VLAN is sized by the number of devices it actually holds, so the blocks run from /24 down to /28, with /29 and /30 for the links. In every subnet the first usable address is the HSRP virtual gateway, the second belongs to R1 and the third to R2.

| VLAN | Department | Devices | Network | Virtual gateway | R1 | R2 |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | Sales | 200 | 10.80.10.0/24 | 10.80.10.1 | .2 | .3 |
| 11 | Support | 90 | 10.80.11.0/25 | 10.80.11.1 | .2 | .3 |
| 12 | IT | 40 | 10.80.11.128/26 | 10.80.11.129 | .130 | .131 |
| 13 | HR | 20 | 10.80.11.192/27 | 10.80.11.193 | .194 | .195 |
| 14 | Finance | 12 | 10.80.11.224/28 | 10.80.11.225 | .226 | .227 |
| 20 | Servers | 10 | 10.80.11.240/28 | 10.80.11.241 | .242 | .243 |
| 30 | Management | 10 | 10.80.12.0/28 | 10.80.12.1 | .2 | .3 |
| 99 | Edge | - | 10.80.12.16/29 | 10.80.12.17 | .18 | .19 |

| Link | Network | Addresses |
| --- | --- | --- |
| R1 to R2 (OSPF) | 10.80.12.24/30 | R1 .25, R2 .26 |
| WAN1 | 198.51.100.0/30 | ISP1 .1, firewall cluster .2 |
| WAN2 | 203.0.113.0/30 | ISP2 .1, firewall cluster .2 |

Addresses that are not handed out by DHCP: SERV at 10.80.11.250 in VLAN 20; the switches at CORE1 10.80.12.11, CORE2 10.80.12.12, ACC1 10.80.12.13 and ACC2 10.80.12.14 in VLAN 30; the firewall cluster at 10.80.12.20 in VLAN 99, with FG-A at 10.80.12.21 and FG-B at 10.80.12.22.

## What the lab implements

The design the lab is built to, phase by phase:

- **Nine VLANs sized by VLSM.** VLAN 10 for Sales down to VLAN 14 for Finance, VLAN 20 for servers, VLAN 30 for management and VLAN 99 for the edge. VTP runs in transparent mode, so each switch holds its own VLAN database and a mistake on one switch cannot wipe the others.
- **A redundant L2 core.** Each access switch trunks to both cores, and CORE1 and CORE2 are joined by EtherChannel Po1 on Eth0/0 and Eth0/1, with all VLANs allowed across it. Rapid-PVST runs on every switch with CORE1 as the root bridge at priority 24576, and VLAN 99 is kept off the access trunks because it belongs to the routers and the firewall only.
- **Port security on the access ports.** Maximum two MAC addresses, sticky learning, violation mode restrict.
- **Router-on-a-stick on both routers.** Each router trunks to both cores and terminates every VLAN as an 802.1Q subinterface.
- **HSRP on every VLAN.** The virtual IP is the default gateway the hosts use, R1 runs priority 110 with preemption and holds the active role, R2 stays standby at the default 100.
- **Split DHCP.** R1 and R2 each serve one half of every user pool, with the ranges written to leave the gateway and router addresses out.
- **OSPF between the two routers.** Process 1, area 0, `passive-interface default` so hello packets stay on the router-to-router link, and MD5 authentication on that link at 10.80.12.24/30.
- **A Windows Server domain.** orbit.local as the AD domain on SERV, with DNS, users and OUs, group policy, file shares and a Veeam backup job.
- **A FortiGate HA pair at the edge.** Two FortiGate 7.0.5 units in active-passive, sharing the cluster address 10.80.12.20 on VLAN 99. The heartbeat is a direct cable between port4 on both units and carries no WAN traffic.
- **Two WAN lines, one switch each.** SW-WAN1 puts both firewalls on 198.51.100.0/30 with ISP1, and SW-WAN2 puts both on 203.0.113.0/30 with ISP2, so whichever unit is active keeps the same public address on each line. SD-WAN runs across the two lines.
- **Edge policies and NAT.** The firewall pair carries the outbound policies and NAT for the inside networks, with AD users and groups as the source objects.

## Verification

Nothing here is verified yet. The lab is being built now, so this section holds no CLI output, no GUI capture and no test result: the only image in the repository is the GNS3 project above.

The section fills in as each phase closes, with the evidence for that phase: the running configuration from the switches and routers, the HSRP and DHCP results from a test host, the domain and group policy checks on the server and the client, and the firewall screens for HA, SD-WAN and the policies.

## Design decisions and known limitations

- **The firewalls come last.** Their policies reference AD users and groups, so the domain has to exist before a policy can be written against it. Building the firewall first would mean writing policies for groups that are not there yet.
- **Two WAN lines from the start.** SD-WAN needs two, and adding the second line later would mean rebuilding the firewall phase.
- **One switch on each WAN line.** A GNS3 NAT node has a single port, and both firewalls have to sit on the same WAN segment so the cluster can share one public address per line.
- **The heartbeat is a direct cable.** Port4 to port4, on no switch, carrying no WAN traffic. It is what makes the two units one cluster.
- **All VLANs route to each other in this lab.** There are no ACLs on the switches or the routers. Separating departments by policy on the firewall is the later, more advanced step.
- **One machine.** The lab does not run every device at once. Each phase lists what to start and what to shut down, because the firewall pair and the servers together are more than the host can carry.

## Environment

- GNS3, with the virtual machines running in VMware.
- FortiGate-VM 7.0.5 for the two firewalls, Cisco IOSvL2 17.15 for the switches, Cisco IOSv 15.2 for the routers.
- Windows Server 2019 for SERV, Windows 10 for Client, VPCS for the ten light hosts.
- Domain orbit.local, site network 10.80.0.0/16.
