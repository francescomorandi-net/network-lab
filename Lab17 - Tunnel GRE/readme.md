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
- Named Standard ACLs for NAT Classification
  
## Verification
- show running-config
- show startup-config
- show ip access-list
- show ip interface
- show ip nat translations
- show ip nat statistics
- Generate traffic across NAT boundary to verify translation (ping)
  
## Key Takeaways
Static NAT provides a permanent one-to-one address mapping, Dynamic NAT assigns Inside Global addresses from a configured pool, while PAT allows multiple internal hosts to share a single public address.

NAT classification should be designed clearly and intentionally. In this lab, translation rules were kept non-overlapping to improve readability, predictability, troubleshooting, and maintainability.

NAT and network access policies serve different purposes: NAT provides address translation, while ACLs determine which traffic is permitted or denied. The Restricted network therefore remains explicitly blocked by the existing access policy and is also excluded from NAT classification.
