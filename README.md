<img src="images/banner.png" alt="Cisco Branch Network: MACSATech, Johor branch" width="100%">

<p>
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-14263d?style=flat-square" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/IPv4%20%2B%20IPv6-dual%20stack-2f7fc4?style=flat-square" alt="IPv4 and IPv6 dual stack">
  <img src="https://img.shields.io/badge/AAA-RADIUS-7a62d1?style=flat-square" alt="RADIUS AAA">
  <img src="https://img.shields.io/badge/University%20project-2025-2f9468?style=flat-square" alt="University project, 2025">
</p>

MACSATech is a fictional company with offices in Kuala Lumpur, Johor, Penang and Kelantan. For my Introduction to Networking module at Asia Pacific University, a team of four designed its network, with one branch each.

**I designed, addressed and configured the Johor branch.** This page explains how it works and how I built it.

| At a glance | |
|---|---|
| **Rooms** | Main office, reception, server room, manager room |
| **Network devices** | 1 router, 1 layer 3 switch, 4 access switches, 2 wireless access points |
| **Servers** | DHCP, FTP, IoT, AAA (RADIUS), Syslog |
| **Addressing** | `192.168.2.0/24` and `FD00:DB8:B::/48` |
| **Routing** | Static IPv4 and IPv6 routes to the other three branches |

## Topology

![Johor branch network diagram](images/topology.png)

[See the whole branch in Packet Tracer](images/johor-branch.png)

The branch is a tree. Devices in a room connect to that room's access switch, the four access switches connect to one layer 3 switch, and that switch connects to the branch router.

I chose this layout for three reasons:

- **It is easy to expand.** A new room needs one more access switch and a free port on `JHMSW1`.
- **Faults stay small.** If an access switch or cable fails, only that room goes down.
- **Local traffic stays local.** The layer 3 switch routes between rooms, so that traffic never has to reach the branch router.

## IP addressing

<img src="images/subnets.png" alt="Subnet tree showing how 192.168.2.0/24 is split for the rooms and router links" width="100%">

I had one `/24` for the whole branch. Three rooms got a `/26`. I gave the manager room a smaller `/27` to save addresses for the two `/30` links the switch and router need. The rest of the last `/27`, from `.232` to `.255`, is unused.

| Network | IPv4 | Gateway | IPv6 |
|---|---|---|---|
| Main office | `192.168.2.0/26` | `192.168.2.1` | `FD00:DB8:B:1::/64` |
| Reception | `192.168.2.64/26` | `192.168.2.65` | `FD00:DB8:B:2::/64` |
| Server room | `192.168.2.128/26` | `192.168.2.129` | `FD00:DB8:B:3::/64` |
| Manager room | `192.168.2.192/27` | `192.168.2.193` | `FD00:DB8:B:4::/64` |
| Switch to router | `192.168.2.224/30` | | `FD00:DB8:B:A::/64` |
| Router to internet | `192.168.2.228/30` | | `FD00:DB8:B:B::/64` |

Servers, switches and printers have static addresses because other devices need to find them. The main office PCs, wireless devices and IoT devices get their IPv4 address from DHCP. PCs in the other rooms are static.

## Inside each room

Each room is a star, with every device connected back to one access switch. I chose this because a broken cable or device only affects itself, and adding a device only takes a free port. Every room uses `FE80::2` as its IPv6 gateway.

### Main office

<img src="images/main-office.png" alt="Main office topology in Packet Tracer" width="700">

**Topology.** `JHMOSW1` connects three PCs, an IP phone, a printer, a wireless access point with two laptops, and four IoT devices. One of the PCs connects through the IP phone.

**IP addressing**

| IPv4 network | Subnet mask | Gateway | Usable addresses | IPv6 network |
|---|---|---|---|---|
| `192.168.2.0/26` | `255.255.255.192` | `192.168.2.1` | `.1` to `.62` (62) | `FD00:DB8:B:1::/64` |

The switch is `.2` and the printer is `.3`, both static. Everything else uses DHCP.

**Why I set it up this way.** This room has the most user devices, so a `/26` leaves plenty of room to add more. The PCs and laptops use DHCP so nobody has to set them up by hand. The printer is static because everyone in the room needs to find it at the same address.

**Automation.** The AC turns on when the temperature goes above 22 °C. The lights and coffee machine are controlled by hand from the IoT page.

### Reception

<img src="images/reception.png" alt="Reception topology in Packet Tracer" width="700">

**Topology.** `JHRRSW1` connects a PC through an IP phone, a printer, a wireless access point with a laptop and a tablet, and five IoT devices.

**IP addressing**

| IPv4 network | Subnet mask | Gateway | Usable addresses | IPv6 network |
|---|---|---|---|---|
| `192.168.2.64/26` | `255.255.255.192` | `192.168.2.65` | `.65` to `.126` (62) | `FD00:DB8:B:2::/64` |

The switch is `.66`, the printer is `.67` and the PC is `.68`, all static. The wireless and IoT devices use DHCP.

**Why I set it up this way.** The access point puts the laptop and tablet on the same subnet as the wired devices, so they use the same gateway and can reach the printer directly.

**Automation.** When the fire detector goes off, the sprinkler turns on, and the furnace, AC and lights turn off.

### Server room

<img src="images/server-room.png" alt="Server room topology in Packet Tracer" width="700">

**Topology.** `JHSRSW1` connects all five servers, two PCs, an IP phone, a printer and four IoT devices.

**IP addressing**

| IPv4 network | Subnet mask | Gateway | Usable addresses | IPv6 network |
|---|---|---|---|---|
| `192.168.2.128/26` | `255.255.255.192` | `192.168.2.129` | `.129` to `.190` (62) | `FD00:DB8:B:3::/64` |

The switch is `.130`, the servers are `.131` to `.135`, the printer is `.136`, and the PCs are `.137` and `.138`, all static. Only the IoT devices use DHCP.

**Why I set it up this way.** The servers have their own subnet, separate from the user rooms, and every room reaches them through `JHMSW1`. They have to be static because other devices point to them. For example, DHCP requests are forwarded to `.131` and logs are sent to `.135`.

**Automation.** The siren goes off when the motion sensor detects movement. The lights and AC are controlled by hand from the IoT page.

### Manager room

<img src="images/manager-room.png" alt="Manager room topology in Packet Tracer" width="700">

**Topology.** `JHMRSW1` connects a PC through an IP phone, a printer and five IoT devices. The RFID card is scanned at the reader, so it has no cable.

**IP addressing**

| IPv4 network | Subnet mask | Gateway | Usable addresses | IPv6 network |
|---|---|---|---|---|
| `192.168.2.192/27` | `255.255.255.224` | `192.168.2.193` | `.193` to `.222` (30) | `FD00:DB8:B:4::/64` |

The switch is `.194`, the printer is `.195` and the PC is `.196`, all static. The IoT devices use DHCP.

**Why I set it up this way.** This is the only room with a `/27`. It still has 30 usable addresses, and the space it saves is used for the two `/30` links that connect the switch, the router and the internet.

**Automation.** When the reader sees a valid RFID card, the door unlocks and the lights, CCTV and AC turn on.

IoT devices in Packet Tracer can't use DHCPv6, so I gave each one a static IPv6 address.

## How I built it

Passwords and keys in these snippets are replaced with placeholders.

### 1. Access switches

Each room's switch has a hostname, encrypted passwords, a warning banner and a management address on VLAN 1.

```cisco
hostname JHMOSW1
service password-encryption
enable secret <secret>
!
interface Vlan1
 ip address 192.168.2.2 255.255.255.192
!
ip default-gateway 192.168.2.1
banner motd ^C Authorized users only! ^C
!
line con 0
 password <console-password>
 login
```

### 2. Routing between rooms

The ports on `JHMSW1` are routed ports instead of normal switch ports. Each one holds the gateway address for a room, so the switch can route between rooms by itself.

```cisco
ip routing
ipv6 unicast-routing
!
interface GigabitEthernet1/0/1
 no switchport
 ip address 192.168.2.1 255.255.255.192
 ip helper-address 192.168.2.131
 ipv6 address FE80::2 link-local
 ipv6 address FD00:DB8:B:1::1/64
 ipv6 dhcp server mainoffice
```

### 3. DHCP from one server

One DHCP server holds four pools, one for each room. DHCP requests are broadcasts, and broadcasts don't cross a routed port, so the other rooms could not reach the server directly. `ip helper-address` fixes this by forwarding each request to the server.

```mermaid
sequenceDiagram
    participant PC as Main office PC
    participant SW as JHMSW1
    participant DHCP as DHCP server
    PC->>SW: Discover (broadcast)
    SW->>DHCP: Forwarded to 192.168.2.131
    DHCP->>SW: Offer from the main office pool
    SW->>PC: Offer
    Note over PC,DHCP: Request and acknowledge take the same path
```

For IPv6, the pools on `JHMSW1` give clients the DNS server and domain name.

### 4. RADIUS login

Admin access to `JHMSW1` and `JHR1` is checked by the AAA server at `192.168.2.134`, so accounts are managed in one place. If the server can't be reached, the device falls back to its local credentials.

```cisco
aaa new-model
aaa authentication login default group radius local
aaa authentication enable default group radius enable
!
radius server 192.168.2.134
 address ipv4 192.168.2.134 auth-port 1645
 key <radius-key>
!
line con 0
 login authentication default
line vty 0 4
 login authentication default
```

### 5. Central logging

Both devices send their logs to the Syslog server, so there is a record of access and changes outside the device itself.

```cisco
logging trap debugging
logging 192.168.2.135
```

### 6. Connecting to the other branches

<img src="images/full-network.png" alt="All four MACSATech branches in Packet Tracer" width="700">

This is the whole network, with Johor on the left. `JHR1` connects Johor to the internet router in the middle over a serial link. Static routes send traffic for the other branches to that router. This is the route to one Penang room, in IPv4 and IPv6:

```cisco
ip route 192.168.3.0 255.255.255.192 192.168.2.230
ipv6 route FD00:DB8:C:1::/64 FD00:DB8:B:B::2
```

Johor uses the DNS server in the Kuala Lumpur branch, so name lookups depend on these routes working.

### 7. Servers

| Server | Address | Job |
|---|---|---|
| DHCP | `192.168.2.131` | Gives out IPv4 addresses from four pools |
| FTP | `192.168.2.132` | Shares files across the branch |
| IoT | `192.168.2.133` | Runs the HTTPS control page at `jhiotserver.com` |
| AAA | `192.168.2.134` | Checks admin logins with RADIUS |
| Syslog | `192.168.2.135` | Stores logs from the router and layer 3 switch |

## What I would improve

This was a first-year project. If I built it again, I would:

- **Use OSPF instead of static routes.** Every new subnet currently needs a new route on several devices.
- **Add a second path.** The branch depends on one layer 3 switch and one router.
- **Add access lists between rooms.** Reception devices should only reach the servers they need.

## Open it yourself

1. Install Cisco Packet Tracer, free from [Cisco Networking Academy](https://www.netacad.com).
2. Download [`macsatech-network.pka`](macsatech-network.pka) and open it. Johor is on the left side of the map.
3. Wait for the links to turn green, then try these from `JHMOPC1` in the Johor main office:
   - `ipconfig` to see the address it got from DHCP
   - `ping 192.168.2.131` to reach the server room
   - `https://jhiotserver.com` in the web browser to load the IoT login page

The accounts inside the file are simple ones made up for this project.

## Credits

This was a team project by four students. The Johor branch is my work, and the other three branches were built by my teammates.

**Istiaque Ahmed Ifty** · Computer Science (Cyber Security), Asia Pacific University · [LinkedIn](https://www.linkedin.com/in/istiaqueifty)
