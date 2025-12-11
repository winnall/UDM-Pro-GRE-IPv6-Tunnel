# UDM Pro GRE IPv6 Tunnel Architecture

## Overview
This Ansible playbook configures a GRE-over-IPv4 tunnel for IPv6 routing on UniFi Dream Machine Pro, providing multi-VLAN IPv6 distribution with provider-assigned /48 prefix delegation.

## Design Constraints & Solutions

### 1. UDM Firmware Limitations
**Issue:** UDM firmware treats all GRE interfaces as WAN_FAILOVER, preventing host-level IPv6 traffic through GRE tunnels.

**Solution:** 
- Migrated from `gre6` → `gre-ipv6` to avoid reserved interface names
- Implemented source-policy routing (table 100) for UDM host traffic
- **Result:** Clients work perfectly, UDM host IPv6 blocked by firmware (architectural limitation)

### 2. IPv6 Prefix Consistency
**Issue:** Old configuration created split-brain environment with mixed prefixes (2001:67c:104d vs YOUR_ROUTED_PREFIX).

**Solution:**
- Complete cleanup of all 2001:67c:104d prefixes
- Standardized on provider-assigned YOUR_ROUTED_PREFIX/48 prefix
- Multi-VLAN deployment with hex-mapped /64 subnets

## Network Architecture

```
Provider (YOUR_PROVIDER)
├── GRE Server: YOUR_PROVIDER_IP
└── Routed Prefix: YOUR_ROUTED_PREFIX/48

UDM Pro (YOUR_WAN_IP)
├── gre-ipv6 tunnel → YOUR_PROVIDER_IP
├── Inner IPv4: YOUR_INNER_IPV4/30
├── Inner IPv6: YOUR_TUNNEL_IPV6/126
└── Multi-VLAN Distribution:
    ├── br0  → YOUR_ROUTED_PREFIX:4::/64   (VLAN 4)
    ├── br8  → YOUR_ROUTED_PREFIX:8::/64   (VLAN 8)
    ├── br24 → YOUR_ROUTED_PREFIX:18::/64  (VLAN 24)
    ├── br32 → YOUR_ROUTED_PREFIX:20::/64  (VLAN 32)
    ├── br48 → YOUR_ROUTED_PREFIX:30::/64  (VLAN 48)
    ├── br56 → YOUR_ROUTED_PREFIX:38::/64  (VLAN 56)
    ├── br64 → YOUR_ROUTED_PREFIX:40::/64  (VLAN 64)
    ├── br72 → YOUR_ROUTED_PREFIX:48::/64  (VLAN 72)
    ├── br104→ YOUR_ROUTED_PREFIX:68::/64  (VLAN 104)
    └── br160→ YOUR_ROUTED_PREFIX:a0::/64  (VLAN 160)
```

## Implementation Details

### Tunnel Configuration
- **Interface:** `gre-ipv6` (avoids UDM reserved names)
- **Outer Endpoints:** WAN IPv4 (YOUR_WAN_IP) → Provider (YOUR_PROVIDER_IP)
- **Inner Endpoints:** YOUR_INNER_IPV4/30 ↔ PROVIDER_INNER_IPV4/30
- **IPv6 Endpoints:** YOUR_TUNNEL_IPV6/126 ↔ PROVIDER_TUNNEL_IPV6/126
- **MTU:** 1476 (accounting for GRE overhead)

### Multi-VLAN IPv6 Assignment
- **Hex Conversion:** VLAN number → hex for subnet ID
- **Router Address:** ::1/64 on each VLAN bridge
- **RA Advertisements:** Automatic via UDM's radvd integration
- **Firewall Rules:** IPv6 forwarding enabled for all VLANs

### Persistence Mechanism
- **Boot Script:** `/mnt/data/on_boot.d/10-gre-ipv6.sh`
- **Log File:** `/var/log/gre-ipv6-tunnel.log`
- **Survives:** UDM reboots and UniFi OS updates

## Operational Status

### ✅ Working Components
- GRE tunnel establishment and maintenance
- Multi-VLAN IPv6 prefix distribution
- Client IPv6 connectivity (full internet access)
- Router advertisements and DNS configuration
- Boot persistence and automatic recovery

### ❌ UDM Firmware Limitation
- **UDM Host IPv6:** Cannot originate IPv6 traffic through GRE tunnel
- **Root Cause:** UDM firmware classifies GRE as WAN_FAILOVER
- **Impact:** `ping6 ipv6.google.com` from UDM fails (100% packet loss)
- **Workaround:** Use dedicated IPv6 host or WireGuard tunnel (future enhancement)

## Verification Commands

```bash
# Tunnel status
ip addr show gre-ipv6

# Expected output:
# gre-ipv6@NONE: <POINTOPOINT,NOARP,UP,LOWER_UP> mtu 1476 qdisc noqueue state UNKNOWN
#     link/gre YOUR_WAN_IP peer YOUR_PROVIDER_IP
#     inet YOUR_INNER_IPV4 scope global gre-ipv6
#     inet6 YOUR_TUNNEL_IPV6 scope global
#     inet6 fe80::200:5efe:YOUR_WAN_HEX/64 scope link

# IPv6 routing table
ip -6 route show | grep -E '(default|YOUR_ROUTED_PREFIX)'

# Expected output:
# YOUR_ROUTED_PREFIX:4::/64 dev br0 proto kernel metric 256
# YOUR_ROUTED_PREFIX:8::/64 dev br8 proto kernel metric 256
# [... all VLAN subnets ...]
# YOUR_ROUTED_PREFIX::/48 dev gre-ipv6 metric 1024
# default via PROVIDER_TUNNEL_IPV6 dev gre-ipv6 metric 1024

# Multi-VLAN prefix assignment
ip -6 addr show | grep 'YOUR_ROUTED_PREFIX'

# Expected output (should show only correct prefixes, no old ones):
# inet6 YOUR_ROUTED_PREFIX:4::1/64 scope global
# inet6 YOUR_ROUTED_PREFIX:8::1/64 scope global
# [... all VLAN router addresses ...]

# Client connectivity test (from LAN device)
ping6 ipv6.google.com

# Expected: Successful replies with <30ms latency

# Tunnel endpoint test
ping6 PROVIDER_TUNNEL_IPV6

# Expected: Successful replies confirming tunnel works

# UDM host limitation test (expected to fail)
ping6 ipv6.google.com

# Expected: 100% packet loss (UDM firmware limitation)

# Log monitoring
tail -f /var/log/gre-ipv6-tunnel.log

# Expected: Shows successful tunnel establishment and VLAN configuration
```

## Future Enhancements

### Option A: Current Solution (Recommended)
- Accept UDM firmware limitation
- UDM acts as IPv6 router only
- Move host IPv6 needs to dedicated servers

### Option B: Off-UDM Tunnel
- Move GRE to dedicated Linux router (NanoPi R2S, RPi5)
- UDM becomes pure IPv6 router on LAN side
- Full control over routing and firewall

### Option C: WireGuard Migration
- Replace GRE with WireGuard over IPv4
- Avoids UDM firmware GRE limitations
- Requires provider WireGuard support

## Security Considerations

- **GRE Protocol:** IPv4 protocol 47 allowed from provider only
- **IPv6 Forwarding:** Enabled for LAN interfaces only
- **Firewall Rules:** Specific to gre-ipv6 interface
- **No NAT:** Pure IPv6 routing with provider-assigned prefixes

## Maintenance

- **Monitoring:** Built-in tunnel monitoring with auto-recovery
- **Logging:** Comprehensive logging for troubleshooting
- **Updates:** Ansible idempotent for safe re-runs
- **Backup:** Configuration preserved across firmware updates
