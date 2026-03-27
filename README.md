# network-segmentation-lab
This project demonstrates the design and implementation of a segmented network using VLANs, inter-VLAN routing, DHCP, and Access Control Lists (ACLs) to improve security and control traffic between networks.
## Network Design
- VLAN 10: Admin Network (192.168.10.0/24)
- VLAN 20: Guest Network (192.168.20.0/24)

A router-on-a-stick configuration was used to enable communication between VLANs.

## Technologies Used
- Cisco Packet Tracer
- VLANs
- Inter-VLAN Routing
- DHCP
- ACL (Access Control Lists)

## Key Configurations

### VLAN Segmentation
- Created VLAN 10 (Admin) and VLAN 20 (Guest)
- Assigned switch ports to appropriate VLANs
- <img width="607" height="447" alt="vlan configurations" src="https://github.com/user-attachments/assets/0557b67d-bda6-4bb4-ae6d-8c9291a02d45" />


### Inter-VLAN Routing
- Configured subinterfaces on the router:
  - fa0/0.10 → 192.168.10.1
  - fa0/0.20 → 192.168.20.1

### DHCP
- Configured DHCP pools for both VLANs
- Automatically assigned IP addresses to hosts
- <img width="268" height="90" alt="ip dhcp set up" src="https://github.com/user-attachments/assets/cad33057-b774-4e1d-abaf-bbe5c890f27d" />


### Access Control (Security)
- Implemented ACL to block Guest network from accessing Admin network

```
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit ip 192.168.20.0 0.0.0.255 any
```

- Applied ACL inbound on VLAN 20 interface
- <img width="453" height="116" alt="Deny rule to guest" src="https://github.com/user-attachments/assets/359b87be-2994-403b-97a3-13ba81d098ca" />


## Testing & Validation
<img width="570" height="423" alt="Topology" src="https://github.com/user-attachments/assets/b8e5e6e5-b761-4d94-bba4-9edf083fd460" />

### Successful Tests
- Devices within the same VLAN can communicate
- <img width="378" height="165" alt="admins can communicate" src="https://github.com/user-attachments/assets/58d2a57e-996d-44f5-9052-c8ed5567e8b5" />

### Blocked Traffic
- Guest VLAN cannot access Admin VLAN
- Guest-to-Admin traffic is denied as expected
- <img width="388" height="115" alt="guest cant ping admin" src="https://github.com/user-attachments/assets/f0c8599e-f906-41f0-be72-026b2911a86c" />


### Observations
- Due to ACL behavior, ICMP replies from Guest to Admin are also blocked
- This highlights how ACL direction impacts return traffic

## Key Learnings
- Importance of VLAN segmentation in network security
- How ACLs control traffic flow between networks
- Understanding stateless behavior of ACLs
- Structured troubleshooting using ping and interface checks

## Future Improvements
- Implement NAT for internet simulation
- Restrict access by port (e.g., allow HTTP only)
- Add firewall rules for more advanced security
