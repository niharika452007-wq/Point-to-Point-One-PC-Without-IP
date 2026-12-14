# Point-to-Point-One-PC-Without-IP
#  Point-to-Point Topology – One PC Without IP Address

## 1. Introduction

A **Point-to-Point Topology** is a network topology in which two devices are directly connected through a communication link.

In this experiment, two computers (PC0 and PC1) are connected directly. However, an IP address is configured only on PC0, while PC1 does not have an IP address.

## 2. Components Used

| Component | Description |
|---|---|
| PC0 | First computer with an IP address |
| PC1 | Second computer without an IP address |
| Ethernet Cable | Connects both computers |
| Cisco Packet Tracer | Network simulation software |

## 3. IP Address Configuration

### PC0 Configuration

- IP Address: `192.168.1.1`
- Subnet Mask: `255.255.255.0`

### PC1 Configuration

- IP Address: Not configured
- Subnet Mask: Not configured

## 4. Working Procedure

**Step 1: Add Devices**
- Open Cisco Packet Tracer.
- Add two PCs (PC0 and PC1).

**Step 2: Connect Devices**
- Select an appropriate Ethernet cable.
- Connect PC0 and PC1 directly.

**Step 3: Configure PC0**
- Click PC0.
- Open Desktop → IP Configuration.
- Enter:
  - IP Address: `192.168.1.1`
  - Subnet Mask: `255.255.255.0`

**Step 4: Leave PC1 Unconfigured**
- Click PC1.
- Keep the IP address field empty.

## 5. Expected Result

- Both computers are physically connected.
- PC0 has an IP address configured.
- PC1 does not have an IP address.
- Successful IP communication cannot be established because PC1 has no IP configuration.

## 6. Advantages

1. Simple network setup.
2. Easy to understand IP configuration.
3. Demonstrates the importance of IP addressing.
4. Useful for basic networking experiments.

## 7. Limitations

1. PC1 cannot participate in normal IPv4 communication without an IP address.
2. Communication between both computers cannot be tested successfully using the ping command.
3. Both devices need suitable IP configurations for normal IPv4 communication.

## 8. Conclusion

Successfully created a Point-to-Point network topology using Cisco Packet Tracer with two directly connected computers, where an IP address is assigned only to PC0. This experiment demonstrates the importance of IP address configuration for network communication.

