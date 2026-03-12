# Packet Tracer Lab: Large-Scale Router Topology

This repository contains a Cisco Packet Tracer lab featuring a central switch connected to 171 ISR4331 routers. Each router is linked via its GigabitEthernet0/0/0 interface to a unique FastEthernet port on the switch (Fa0/1 to Fa0/171).

## Purpose
This topology was built to explore:
- Large-scale network behavior
- Routing protocol scalability (OSPF, EIGRP, BGP)
- VLAN trunking and inter-VLAN routing
- DHCP server configurations across multiples 

## Files
- `large_topology.pkt` – The Packet Tracer file
- `screenshot.png` – Overview of the topology (the image you provided)

## How to Use
1. Open the `.pkt` file in Cisco Packet Tracer (version 8.x or later).
2. Explore the connections and device configurations.
3. Modify or expand the lab as needed.

## Notes
- All routers are ISR4331 with default configurations.
- The switch is a generic 2960 or similar (assumed from FastEthernet ports).
- IP addressing is not configured by default – you can add your own scheme.