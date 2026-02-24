<div align="center">

# OSPF Partial Mesh: Four Branches with DHCP on the Routers

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

Four branch routers joined by five serial links in OSPF area 0. Here the routers themselves are the DHCP servers.

| Item | Detail |
|---|---|
| **Lab date** | 25 February 2026 |
| **Routing** | OSPF process 1, area 0 |
| **WAN** | Five serial links between four routers |
| **VLANs** | Two wired and one Wi-Fi VLAN per branch |
| **DHCP** | IOS DHCP pools on the routers |
| **Management** | SSH on BRANCH-D, Telnet on BRANCH-B |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### OSPF neighbors

BRANCH-D has three FULL neighbors.

![OSPF neighbors](01-ospf-neighbors.png)

### OSPF routes

Every branch network is learned through OSPF.

![OSPF routes](02-ospf-routes.png)

### Route table equal cost paths

Several networks have two equal-cost paths.

![Route table equal cost paths](03-route-table-equal-cost-paths.png)

### Show IP protocols

The networks advertised in area 0, and the four routing sources.

![Show IP protocols](04-show-ip-protocols.png)

### DHCP bindings

Six clients received an address from the router.

![DHCP bindings](05-dhcp-bindings.png)

### DHCP pool usage

Pool 70: 254 addresses, 2 leased.

![DHCP pool usage](06-dhcp-pool-usage.png)

### Telnet branch B routes

Telnet to BRANCH-B, then `show ip route`.

![Telnet branch B routes](07-telnet-branch-b-routes.png)

### Telnet branch B config

The DHCP pools in the running configuration of BRANCH-B.

![Telnet branch B config](08-telnet-branch-b-config.png)

### SSH user1

SSH to BRANCH-D as user1.

![SSH user1](09-ssh-user1.png)

### SSH user2

A second SSH user.

![SSH user2](10-ssh-user2.png)

### Ping between branches

A wireless client pings two other branches.

![Ping between branches](11-ping-between-branches.png)

## Key Takeaways

- More links mean more neighbors and more equal-cost paths, so one failure does not isolate a branch.
- `show ip dhcp binding` is the first command when a client has no address.
- `show ip protocols` answers which networks are advertised without reading the whole configuration.

## Files

| File | Description |
|---|---|
| `OSPF-Partial-Mesh-Four-Branches-with-IOS-DHCP.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-ospf-neighbors.png` to `11-ping-between-branches.png` | Verification screenshots |

*Lab completed on 25 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
