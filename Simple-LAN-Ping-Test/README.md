# Day 02 – Simple LAN Connection & Ping Test

## Objective
To create a simple Local Area Network (LAN) using Cisco Packet Tracer and test communication between PCs using the ping command.

## Devices Used
- 3 PC-PT devices
- Cisco 2960 switch

## Network Topology
Three PCs are connected to one Cisco 2960 switch.

## IP Addressing

| Device | IP Address |
|---|---|
| PC0 | 10.1.1.1 |
| PC1 | 10.1.1.2 |
| PC2 | 10.1.1.3 |

## Ping Test
Command used from PC0:

```bash
ping 10.1.1.3
```

## Result
The ping test from PC0 (10.1.1.1) to PC2 (10.1.1.3) was successful.

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

## What I Learned
- What a Local Area Network (LAN) is
- Connecting multiple PCs using a switch
- Assigning IP addresses to PCs
- Using the ping command
- Checking connectivity between devices

## Practice Checklist
- [x] Created a simple LAN topology
- [x] Connected three PCs to a Cisco 2960 switch
- [x] Assigned IP addresses
- [x] Tested connectivity using ping
- [x] Verified successful communication
