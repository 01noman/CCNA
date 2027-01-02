# RIP Routing Lab (Cisco Packet Tracer)

A multi-router network built in Cisco Packet Tracer, using RIP (Routing Information Protocol) so that all five LANs can reach each other.

## Topology

![Network topology](images/topology.png)

### Interface labels

![Topology with interface labels](images/topology-interfaces.png)

## Devices

| Device | Model | Quantity |
|---|---|---|
| Routers (Router0–Router3) | Cisco 2911 | 4 |
| Router (Router4) | Cisco 2901 | 1 |
| Switches (Switch0–Switch4) | Cisco 2960-24TT | 5 |
| PCs (PC0–PC9) | PC-PT | 10 |

## LAN Networks

| Network | Subnet Mask | Gateway | Router (Interface) | Switch | PCs |
|---|---|---|---|---|---|
| 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | Router0 (Gig0/0) | Switch0 | PC0, PC4 |
| 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | Router2 (Gig0/0) | Switch2 | PC2, PC6 |
| 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | Router1 (Gig0/0) | Switch1 | PC1, PC5 |
| 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | Router3 (Gig0/0) | Switch3 | PC3, PC7 |
| 192.168.50.0/24 | 255.255.255.0 | 192.168.50.1 | Router4 (Gig0/0) | Switch4 | PC8, PC9 |

## Router-to-Router Links

All links use a /30 mask (255.255.255.252), which gives two usable addresses per link.

| Network | Usable Hosts | Broadcast | Connection | Type |
|---|---|---|---|---|
| 10.0.1.0/30 | 10.0.1.1 – 10.0.1.2 | 10.0.1.3 | Router1 Gig0/1 ↔ Router0 Gig0/1 | GigabitEthernet |
| 10.0.2.0/30 | 10.0.2.1 – 10.0.2.2 | 10.0.2.3 | Router1 Gig0/2 ↔ Router2 Gig0/2 | GigabitEthernet |
| 10.0.3.0/30 | 10.0.3.1 – 10.0.3.2 | 10.0.3.3 | Router2 Gig0/1 ↔ Router3 Gig0/1 | GigabitEthernet |
| 10.0.4.0/30 | 10.0.4.1 – 10.0.4.2 | 10.0.4.3 | Router3 Gig0/2 ↔ Router0 Gig0/2 | GigabitEthernet |
| 10.0.5.0/30 | 10.0.5.1 – 10.0.5.2 | 10.0.5.3 | Router4 Se0/3/0 ↔ Router1 Se0/3/0 | Serial |

Router0, Router1, Router2 and Router3 form a ring, so there is an alternate path if one of the ring links fails. Router4 connects to the ring through Router1.

## RIP Configuration

RIP version 2 is used with automatic summarization disabled. Run these commands on each router.

### Router0
```
enable
configure terminal
router rip
 network 192.168.10.0
 network 10.0.0.0
end
write memory
```

### Router1
```
enable
configure terminal
router rip
 network 192.168.30.0
 network 10.0.0.0
end
write memory
```

### Router2
```
enable
configure terminal
router rip
 network 192.168.20.0
 network 10.0.0.0
end
write memory
```

### Router3
```
enable
configure terminal
router rip
 network 192.168.40.0
 network 10.0.0.0
end
write memory
```

### Router4
```
enable
configure terminal
router rip
 network 192.168.50.0
 network 10.0.0.0
end
write memory
```

## Verification

On any router:

```
show ip route
show ip protocols
show ip interface brief
```

Routes learned through RIP are marked with `R` in the routing table.

From a PC, test connectivity to another LAN:

```
ping 192.168.50.1
tracert 192.168.50.1
```

## How to Use

1. Clone or download this repository.
2. Open the `.pkt` file in Cisco Packet Tracer.
3. Wait for the links to come up and RIP to converge.
4. Ping between PCs in different LANs.
