# Lab17 - Tunnel GRE

## Objective 
Implementation of a GRE tunnel between two edge routers to enable communication between multiple private networks belonging to two remote sites across a WAN infrastructure.

The tunnel allows original IP packets to be transported through GRE encapsulation while maintaining compatibility with the existing NAT/PAT configurations and ACL-based security policies.

### Design Note
This lab was developed using the existing NAT/PAT demonstration infrastructure as a starting point, adding a second remote site with multiple private networks to simulate communication between two enterprise networks across a WAN.

The GRE tunnel was configured between the edge routers of the two sites, using the IP addresses of their respective WAN interfaces as tunnel endpoints. This configuration allows traffic from multiple private subnets to be transported through a single logical connection, without requiring a separate tunnel for each network.

Routing was configured to forward traffic destined for remote private networks through the GRE tunnel, while maintaining the normal WAN path for other destinations. This allows the existing NAT/PAT configurations to continue handling traffic toward the external network, while communications between the two sites preserve the original private IP addresses.

This behavior was also observed with Server0, which already has a Static NAT translation mapping its private IP address to a dedicated external IP address. Despite this configuration, when Server0 communicates with the remote site's private networks through the GRE tunnel, its original private IP address is preserved inside the encapsulated packet, without being replaced by the external address associated with the static translation. This demonstrates how NAT configurations can coexist with inter-site communication that preserves private IP addressing.

Another particularly interesting aspect concerns the interaction between GRE and ACL-based security policies. Although PC4 cannot directly reach the WAN addresses 8.8.8.8 and 8.8.8.16 due to the configured restrictions, it can successfully communicate with hosts on the remote private networks through the GRE tunnel. This behavior demonstrates how encapsulation changes the outer IP information used for packet forwarding and filtering across the WAN.

Cisco Packet Tracer Simulation Mode was also used to directly observe GRE encapsulation, verifying that the original IP packet is preserved inside the new IP packet used for communication between the routers.

#### Prerequisites 
Lab13 - IPv4 Address Translation - (NAT-PAT)

## Topology
![Lab 17 Topology](Lab17_Tunnel_GRE.png)

## Technologies
- Cisco Devices
- Cisco IOS
- IPv4
- Static NAT
- Dynamic NAT
- NAT Overload/PAT
- Named Standard ACLs for NAT Classification and filtering
- GRE (Generic Routing Encapsulation)
  
## Verification
- show running-config
- show startup-config
- show ip access-lists
- show ip interface
- show interfaces tunnel 1
- show ip nat translations
- show ip nat statistics
- Verify end-to-end connectivity between the private networks of both sites using ping.
- Verify that existing NAT/PAT configurations continue to operate correctly.
- Verify that Server0 preserves its private IP address when communicating through the GRE tunnel.
- Verify that PC4 cannot directly reach the WAN addresses 8.8.8.8 and 8.8.8.16, but can reach remote private hosts through GRE.
- Verify GRE encapsulation using Cisco Packet Tracer Simulation Mode.

## Key Takeaways
This lab demonstrates how GRE allows multiple private networks belonging to remote sites to communicate through a single logical tunnel, without requiring a dedicated connection for each subnet.

Integration with an existing NAT/PAT and ACL infrastructure provided a deeper understanding of the relationship between routing, address translation, and encapsulation, highlighting how the selected path and the point where security policies are applied affect packet processing.

Connectivity tests and packet analysis in Simulation Mode allowed direct observation of GRE operation and helped clarify the distinction between the original IP addresses and those used to transport traffic across the WAN.
