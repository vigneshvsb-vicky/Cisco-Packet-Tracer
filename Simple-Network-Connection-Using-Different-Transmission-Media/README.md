# Create Simple Network Connection Using Different Transmission Media

## Objective

To create a simple network connection using different transmission media in Cisco Packet Tracer and test connectivity to the Cisco.com server.

## Tools and Devices

- Cisco Packet Tracer
- Home Router-PT-AC (Wireless Router)
- PC-PT
- Laptop-PT
- Cable Modem-PT
- Cloud-PT (Internet)
- Server-PT (Cisco.com)

## Network Topology

The topology contains a home wireless router connected to:
- A PC through a wired connection
- A laptop through a wireless connection
- A cable modem, which connects to the Internet cloud
- A Cisco.com server beyond the cloud

## PC Network Configuration

The PC was configured to obtain its network settings automatically using DHCP.

| Setting | Observed value |
|---|---|
| IP Address | 192.168.0.101 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.0.1 |
| DNS Server | 208.67.220.220 |

## Connectivity Test

The PC command prompt shows these commands:

```text
ipconfig /release
ipconfig /renew
ping cisco.com
```

The ping test resolved cisco.com to 208.67.220.220 and received 4 replies.

| Ping result | Value |
|---|---:|
| Packets sent | 4 |
| Packets received | 4 |
| Packets lost | 0 (0% loss) |

## Screenshots

### Network Topology

![Cisco Packet Tracer network topology](./Screenshot%202026-12-18%20195333.png)

### PC DHCP and Ping Test

![PC DHCP configuration and successful ping test](./Screenshot%202026-12-18%20195420.png)

## What I Learned

- Connecting wired and wireless devices to a home router
- Understanding the role of a cable modem and Internet cloud
- Obtaining IP configuration through DHCP
- Using `ipconfig /release` and `ipconfig /renew`
- Testing DNS resolution and network connectivity using `ping`

## Project Status

- [x] Network topology created
- [x] PC received DHCP configuration
- [x] DNS resolution and ping test successful
- [x] Original colour topology and ping screenshots uploaded
- [ ] Packet Tracer `.pkt` file uploaded

## Note

The IP settings and ping results above are transcribed from the provided Packet Tracer screenshots. The Packet Tracer project file has not yet been provided.
