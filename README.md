# Segmented Campus Network using Cisco Packet Tracer

This network uses five VLANs, DHCP, four ACLs, and SSH locked to IT to culminate into a sample campus network. The network heavily builds upon the concept of least privilege by providing internal access to only devices who need the access. This project not only helped me turn my Network+ skills into real, applicable setups, but helped introduce me to setups I'll need to know for future certifications and projects.

![Topology](topology.png)

## Goals
1. Segment the network using VLANs to simulate the security needed in real campus networks
2. Implement least privilege by using ACLs to enact security policies that keep network segmentation possible
3. Get a feel for automating IP address assignments with DHCP

## Network design
**VLAN** | **Name** | **Network** | **Switch Ports**

10 | Students | 192.168.10.0/24 | g1/0/1-2

20 | Staff | 192.168.10.0/24 | g1/0/3-4

30 | Guests | 192.168.10.0/24 | g1/0/5-6

40 | Servers | 192.168.10.0/24 | g1/0/7-8

99 | IT | 192.168.10.0/24 | g1/0/9

## Access Policy
- **Students**
  - Devices on VLAN 10
  - Internet (203.0.113.10)
  - Portal (192.168.40.10)
- **Staff**
  - Devices on VLAN 20
  - Internet (203.0.113.10)
  - Portal (192.168.40.10) and Records (192.168.40.20)
- **Guests**
  - Devices on VLAN 30
  - Internet (203.0.113.10)
- **IT**
  - Devices on VLAN 10, 20, 30, 40
  - Internet (203.0.113.10)
  - SSH

## Testing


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


\
### DHCP Failing on Staff and Guest VLANs

After implementing DHCP into the network, I expected every address in the network to receive an IP address specific to the VLAN they belonged to (devices in the Student VLAN would receive a 192.168.10.x address, devices in Staff VLAN would receive 192.168.20.x address, and so on), however only devices in the Student VLAN received their correct address; all other addresses received a 169.254.x.x address. Since devices in the Student VLAN received addresses, I knew the trunk port between the router (acting as DHCP server) and switch was working, so it had to be a problem with every VLAN except Student. This hypothesis was correct. The Student VLAN was the only VLAN configured with an IP address, I had glossed over the step when configuring the other VLANs and it presented itself when it came down to assigning IP addresses through DHCP.

## Limitations and Next Steps
1. wireless aps
2. make it better for expansion
3. others
## Files
