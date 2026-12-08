# Connecting Two Different LANs Using a Router

## Objective

To connect two separate Local Area Networks (LANs) through a router in Cisco Packet Tracer and prepare the network for communication between devices on both LANs.

## Tools Used

- Cisco Packet Tracer
- 1 PT8200 Router
- 2 Cisco 2960-24TT Switches
- 4 PC-PT end devices

## Network Topology

The topology contains two LANs connected through one central router:

- **LAN 1:** Computer 1 and Computer 2 are connected to Switch 0.
- **LAN 2:** Computer 3 and Computer 4 are connected to Switch 1.
- **Router 0:** Connects Switch 0 and Switch 1, providing the path between the two LANs.

![Network topology](network-topology.png)

## Network Design

| LAN | End devices | Connecting switch | Router connection |
| --- | --- | --- | --- |
| LAN 1 | Computer 1, Computer 2 | Switch 0 | Router 0 |
| LAN 2 | Computer 3, Computer 4 | Switch 1 | Router 0 |

Each LAN must use its own IP network/subnet. The router interfaces connected to the two LANs must have IP addresses belonging to their respective subnets. Each PC must use the router interface on its own LAN as its default gateway.

> **Addressing note:** The uploaded topology screenshot does not show the PCs' IP configuration or the router interface addresses. Add the exact IP addresses, subnet masks, default gateways, and router interface configuration here after confirming them in the Packet Tracer file. No IP values have been assumed in this README.

## Verification

Use the PC Command Prompt to test communication between devices on different LANs:

```text
ping <IP-address-of-a-PC-in-the-other-LAN>
```

The screenshot shows an ICMP PDU from Computer 1 to Computer 3 in the Simulation panel with the status **In Progress** at the captured moment. A successful ping result is not confirmed by this screenshot; verify that the ICMP test completes successfully in Realtime or Simulation mode.

## What This Lab Covers

- Building two separate LANs using switches and PCs
- Connecting both LANs to a router
- Understanding that different LANs require different IP networks
- Configuring router interfaces and PC default gateways
- Testing communication between networks using ICMP ping

## Project Files

- `network-topology.png` — topology screenshot (to be added)
- `*.pkt` — Cisco Packet Tracer project file (not included yet)

## Practice Checklist

- [ ] Create LAN 1 with two PCs and Switch 0
- [ ] Create LAN 2 with two PCs and Switch 1
- [ ] Connect both switches to Router 0
- [ ] Assign IP addresses from two different subnets
- [ ] Configure router interface IP addresses and enable the interfaces
- [ ] Set the correct default gateway on all PCs
- [ ] Verify communication between the two LANs using ping
- [ ] Save the Packet Tracer project file

## Learning Note

A switch connects devices within the same LAN. A router connects different IP networks and forwards packets between them. Each PC needs a correct IP address, subnet mask, and default gateway for communication across the two LANs.
