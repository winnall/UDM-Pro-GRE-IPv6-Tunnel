# UDM Pro GRE0 Interface Workaround

## 🚨 Important UDM Pro Kernel Quirk

UDM Pro's UniFi OS kernel has a specific behavior with GRE interfaces that differs from standard Linux systems:

### The Problem
- **gre0 is a reserved dummy interface** created by the kernel at boot
- **Cannot be permanently deleted** - UDM Pro's init system recreates it automatically
- **Has incompatible default settings**: `nopmtudisc` conflicts with GRE tunnel `ttl 255` requirement
- **Will interfere with real GRE tunnels** if assigned addresses or brought UP

### The Solution
Instead of fighting the kernel, we work with it:

1. **Neuter gre0** (make it harmless):
   ```bash
   ip -6 addr flush dev gre0          # Remove all IPv6 addresses
   ip link set gre0 down              # Bring interface DOWN
   ip tunnel change gre0 local 0.0.0.0 remote 0.0.0.0  # Clear endpoints
   ```

2. **Use gre1 for real tunnel** (kernel workaround):
   ```bash
   ip tunnel add gre1 mode gre local YOUR_WAN_IP remote YOUR_GRE_ENDPOINT ttl 255
   ```

### Why This Works
- **gre0** = UDM Pro's reserved slot (harmless when neutered)
- **gre1** = Your actual GRE tunnel
- **Routing preference** = Interfaces with actual addresses/routes get priority
- **Persistence** = Setup script re-neuters gre0 on every boot

### Expected Interface States

```bash
# gre0 should always look like this:
7: gre0@NONE: <NOARP> mtu 1476 qdisc noqueue state DOWN group default qlen 1000
    link/gre 0.0.0.0 brd 0.0.0.0

# gre1 should hold your GRE tunnel config:
82: gre1@NONE: <POINTOPOINT,NOARP,UP,LOWER_UP> mtu 1476 qdisc noqueue state UNKNOWN group default qlen 1000
    link/gre YOUR_WAN_IP peer YOUR_GRE_ENDPOINT
    inet YOUR_INNER_IPV4/30 scope global gre1
    inet6 YOUR_INNER_IPV6/126 scope global
```

### Monitoring & Recovery
The monitoring script validates:
- gre0 remains DOWN and address-less
- gre1 stays UP with correct configuration
- If UDM Pro's init reactivates gre0, setup script runs automatically

### Technical Note
Some documentation specifies `gre0`, but on UDM Pro this is impossible due to kernel limitations. The `gre1` workaround provides identical functionality while working within UDM Pro's constraints.

### Verification Commands
```bash
# Check gre0 is neutered:
ip addr show gre0 | grep "state DOWN"

# Check gre1 is working:
ip addr show gre1 | grep "POINTOPOINT"

# Verify routing uses gre1:
ip -6 route | grep "dev gre1"
```

This workaround is UDM Pro-specific and documented for future maintainers.
