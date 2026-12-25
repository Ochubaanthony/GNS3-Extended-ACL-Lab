# GNS3 Extended ACL Lab: ICMP and Port Filtering

**Author:** Anthony Ochuba  
**Platform:** GNS3, Cisco IOS, VPCS  
**Status:** ICMP filtering tested successfully; HTTP filtering is a proposed follow-up exercise.

## Project overview
This project demonstrates **Extended IPv4 Access Control Lists** on a Cisco IOS router. Extended ACLs can match source and destination IP addresses, protocols, and (for TCP/UDP) ports. The lab uses three Cisco IOS nodes named PC1, PC2, and PC3, a router, two switches, and a VPCS endpoint named Server. The VPCS node is suitable for ping tests but does not provide an HTTP service.

## Topology and addressing

| Node | Interface | Address | Gateway/next hop |
|---|---|---|---|
| PC1 | Ethernet1/0 | 192.168.1.15/24 | 192.168.1.1 |
| PC2 | Ethernet1/0 | 192.168.1.25/24 | 192.168.1.1 |
| PC3 | Ethernet1/2 | 192.168.1.35/24 | 192.168.1.1 |
| R1 | Ethernet0/0 | 192.168.1.1/24 | Directly connected |
| R1 | Ethernet0/2 | 192.168.2.1/24 | Directly connected |
| Server (VPCS) | e0 | 192.168.2.45/24 | 192.168.2.1 |
| SW1 and SW2 | Layer 2 | No management IP required | N/A |

PCs connect to SW1, which connects to R1 Ethernet0/0. R1 Ethernet0/2 connects to SW2, which connects to the server.

**Add topology screenshot:** upload your actual image as `images/extended-acl-topology.png` and replace this note with:

`![Extended ACL GNS3 topology](images/extended-acl-topology.png)`

## 1. Basic network setup

### R1 interface configuration
```text
enable
configure terminal
interface Ethernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface Ethernet0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit
end
write memory
show ip interface brief
```

During setup, Ethernet0/0 was initially mistyped as `192.182.1.1`, causing the PCs to fail to reach their gateway. Correcting it to `192.168.1.1` resolved that issue.

### PC configuration (Cisco IOS nodes)
Use the appropriate Ethernet interface on each PC node:

**PC1:**
```text
enable
configure terminal
interface Ethernet1/0
 ip address 192.168.1.15 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 192.168.1.1
end
write memory
```

**PC2:**
```text
enable
configure terminal
interface Ethernet1/0
 ip address 192.168.1.25 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 192.168.1.1
end
write memory
```

**PC3:**
```text
enable
configure terminal
interface Ethernet1/2
 ip address 192.168.1.35 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 192.168.1.1
end
write memory
```

### Server configuration (VPCS syntax)
```text
ip 192.168.2.45 255.255.255.0 192.168.2.1
show ip
ping 192.168.2.1
```

The server successfully pinged its gateway five times. Each PC also successfully reached `192.168.1.1` after the addressing fix.

## 2. Use Case 1: Block PC2 ICMP echo requests to the server (tested)

### Security policy
- Permit PC1 to ping `192.168.2.45`.
- Deny PC2 (`192.168.1.25`) from pinging `192.168.2.45`.
- Permit PC3 to ping `192.168.2.45`.
- Permit other IP traffic.

### R1 configuration
```text
enable
configure terminal
access-list 100 deny icmp host 192.168.1.25 host 192.168.2.45 echo
access-list 100 permit ip any any
interface Ethernet0/0
 ip access-group 100 in
 exit
end
write memory
```

**Explanation:** ACL 100 matches ICMP echo requests with PC2 as source and the server as destination. The next rule permits other IP traffic. Applying it **inbound** on Ethernet0/0 filters packets arriving at R1 from the PC network.

### Test results
From each PC node:
```text
ping 192.168.2.45
```

| Test | Before ACL | After ACL | Result |
|---|---|---|---|
| PC1 → Server | 5/5 (100%) | 5/5 (100%) | PASS: permitted |
| PC2 → Server | 5/5 (100%) | 0/5 (0%) | PASS: denied |
| PC3 → Server | 5/5 (100%) | 5/5 (100%) | PASS: permitted |

These outcomes were observed in GNS3 console screenshots. They are consistent with the intended ACL behavior. The exact `show access-lists` output was not supplied as evidence.

### Verify on R1
```text
show access-lists
show ip interface Ethernet0/0
show running-config
```

## 3. Use Case 2: Protocol and port filtering (example, not yet tested)

| Service | Protocol | Destination port | Example individual deny rule |
|---|---|---|---|
| HTTP | TCP | 80 | `deny tcp any any eq 80` |
| HTTPS | TCP | 443 | `deny tcp any any eq 443` |
| SSH | TCP | 22 | `deny tcp any any eq 22` |
| FTP control | TCP | 21 | `deny tcp any any eq 21` |
| DNS | UDP | 53 | `deny udp any any eq 53` |
| Ping | ICMP | No port | `deny icmp any any echo` |

These are **individual ACL entries**, not complete configurations. An actual ACL requires appropriate matching rules and interface application.

### Objective: Block PC2 HTTP to the server, permit other traffic

**Alternative R1 configuration for a separate exercise:**
```text
enable
configure terminal
access-list 110 deny tcp host 192.168.1.25 host 192.168.2.45 eq 80
access-list 110 permit ip any any
interface Ethernet0/0
 ip access-group 110 in
 exit
end
write memory
```

**Important:** Only one IPv4 ACL can be applied per direction per interface. Applying ACL 110 inbound on Ethernet0/0 **replaces ACL 100** in that direction. This example does not preserve the ICMP restriction. To enforce both restrictions simultaneously, combine the rules in one ACL.

### Command explanation

| Element | Meaning |
|---|---|
| `access-list 110` | Numbered Extended ACL |
| `deny tcp` | Deny matching TCP packets |
| `host 192.168.1.25` | Source PC2 |
| `host 192.168.2.45` | Destination server |
| `eq 80` | Destination TCP port 80 (HTTP) |
| `permit ip any any` | Permit other IP traffic |
| `ip access-group 110 in` | Apply ACL inbound on R1 Ethernet0/0 |

### Expected behavior (not verified)

| Traffic | Expected result |
|---|---|
| PC1 HTTP → Server | Allowed |
| PC2 HTTP → Server | Blocked |
| PC3 HTTP → Server | Allowed |
| PC2 ICMP ping → Server | Allowed |

**Testing limitation:** The current VPCS server does not host an HTTP application. An HTTP-capable server and HTTP client are required to demonstrate and capture evidence for TCP port 80 filtering. Do not report the expected results above as completed tests.

## 4. Troubleshooting and lessons learned

- Check interfaces with `show ip interface brief` and routing with `show ip route`.
- The PCs in this lab are Cisco IOS nodes, so they use a default static route: `ip route 0.0.0.0 0.0.0.0 192.168.1.1`.
- Verify baseline connectivity before applying an ACL.
- Extended ACLs can match source, destination, protocol and TCP/UDP ports; standard ACLs match only the source IPv4 address.
- ACL rule order and interface direction are critical.
- ICMP has message types, not TCP/UDP port numbers.
- A successful ping does not prove an HTTP service is available.

## 5. Suggested evidence folder

```text
images/
  extended-acl-topology.png
  pc1-icmp-allowed.png
  pc2-icmp-blocked.png
  pc3-icmp-allowed.png
  server-gateway.png
```

Upload your own screenshots with these filenames, then embed them in this README. Screenshots are not bundled in this file.

## 6. References

- [Cisco: Configure IP Access Lists](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html)
- [Cisco: Creating an IP Access List and Applying It to an Interface](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/15-mt/sec-data-acl-15-mt-book/sec-create-ip-apply.pdf)

---
*Personal GNS3 lab documentation. ICMP filtering was verified; HTTP port filtering remains a proposed exercise.*
