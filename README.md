# Segmented Campus Network using Cisco Packet Tracer

This network uses five VLANs, DHCP, four ACLs, and SSH locked to IT to culminate into a sample campus network. The network heavily builds upon the concept of least privilege by providing internal access to only devices who need the access. This project not only helped me turn my Network+ skills into real, applicable setups, but helped introduce me to setups I'll need to know for future certifications and projects.

![Topology](topology.png)

## Goals
1. Segment the network using VLANs to simulate the security needed in real campus networks
2. Implement least privilege by using ACLs to enact security policies that keep network segmentation possible
3. Get a feel for automating IP address assignments with DHCP

## Network design
|**VLAN** | **Name** | **Network** | **Switch Ports** |
|---|---|---|---|
| 10 | Students | 192.168.10.0/24 | g1/0/1-2 |
| 20 | Staff | 192.168.20.0/24 | g1/0/3-4 |
| 30 | Guests | 192.168.30.0/24 | g1/0/5-6 |
| 40 | Servers | 192.168.40.0/24 | g1/0/7-8 |
| 99 | IT | 192.168.50.0/24 | g1/0/9 |

- VLANs 10, 20, and 30 each contain two PCs; VLAN 99 contains one PC
- VLAN 40 contains Portal (campus resources: classes, grades, etc.) and Records (sensitive data: financial aid, transcripts, etc.) placeholder servers
- Connected to a Multilayer Switch
- Connected to a Router
- Connected to an Internet server

## Access Policy
+ **Students (VLAN 10)**
  - Other students
  - Internet (203.0.113.10)
  - Portal (192.168.40.10), HTTPS only
+ **Staff (VLAN 20)**
  - Other staff
  - Internet (203.0.113.10)
  - Portal (192.168.40.10) and Records (192.168.40.20), HTTPS only
+ **Guests (VLAN 30)**
  - Other guests
  - Internet (203.0.113.10)
+ **Servers (VLAN 40)**
  - Other servers
  - Replies only: HTTPS to users, ping to IT
+ **IT (VLAN 99)**
  - Ping any device on VLAN 10, 20, 30, and 40
  - Internet (203.0.113.10)
  - Portal (192.168.40.10) and Records (192.168.40.20), HTTPS only
  - SSH to the router and switch

Anything not listed is blocked by ACLs applied inbound on the
router's subinterfaces for VLANs 10, 20, 30 and 40.

Rule order matters in an ACL because access lists are read top to bottom so the most specific rules should be placed at the top instead of the bottom to avoid being read over by a more broad rule.

The SSH ACL only allows SSH to be performed by devices with a 192.168.99.x address (devices in IT vlan).
## Testing
Screenshots of every test are in [tests](tests) folder.

| Student1: Records blocked | Staff1: Records allowed |
|---|---|
| ![Student1 blocked from Records server](tests/test2.png) | ![Staff1 reaching Records server](tests/test6.png) |

## Troubleshooting
### The router gives no warning when an ACL name doesn't match

When creating the ACL for the Student VLAN, the router gave me no warning for using the wrong name. The correct command to type was the former but instead I typed the latter. The router had accepted the STUDENT_in version even though I had only configured the STUDENT_IN version. It took about fifteen minutes to find and resolve the problem until I looked back at the logs, noticing a mismatch between the access list I had created and the one that was assigned to the interface.
```
interface g0/0/0.10
  ip access-group STUDENT_IN in
```
```
interface g0/0/0.10
  ip access-group STUDENT_in in
```



### DHCP Failing on Staff and Guest VLANs

After implementing DHCP into the network, I expected every address in the network to receive an IP address specific to the VLAN they belonged to (devices in the Student VLAN would receive a 192.168.10.x address, devices in Staff VLAN would receive 192.168.20.x address, and so on), however only devices in the Student VLAN received their correct address; all other addresses received a 169.254.x.x address. Since devices in the Student VLAN received addresses, I knew the trunk port between the router (acting as DHCP server) and switch was working, so it had to be a problem with every VLAN except Student. This hypothesis was correct. The Student VLAN was the only VLAN configured with an IP address, I had glossed over the step when configuring the other VLANs and it presented itself when it came down to assigning IP addresses through DHCP.

## Limitations (next steps)
+ No PAT on the internet link yet
+ No wireless access points
+ All staff can reach Records
+ Guests can still reach each other
+ Not much room currently for expansion

## Files
[Campus Network File](campus network.pkt)

[Router Configuration](router-config.txt)

[Switch Configuration](switch-config.txt)
