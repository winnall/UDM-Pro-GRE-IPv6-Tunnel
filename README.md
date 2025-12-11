# UDM Pro GRE IPv6 Tunnel

🚀 **Production-ready GRE IPv6 tunnel for UniFi UDM Pro with multi-VLAN distribution**

**Status: ✅ Production Ready** - Successfully migrated from `gre6` → `gre-ipv6` with complete multi-VLAN IPv6 deployment.

This project provides a complete Ansible-based solution for deploying GRE IPv6 tunnels on UniFi Dream Machine Pro (UDM Pro), including automatic configuration, monitoring, and persistence across reboots.

## ✨ Features

- **✅ Automated GRE tunnel setup** with gre-ipv6 interface (avoids UDM firmware conflicts)
- **✅ Multi-VLAN IPv6 distribution** across 10 VLANs with hex-mapped /64 subnets
- **✅ Clean prefix deployment** (YOUR_ROUTED_PREFIX/48 only - old prefixes removed)
- **✅ IPv6 router advertisements** (radvd) for LAN clients
- **✅ Boot persistence** survives UDM reboots and UniFi OS updates
- **✅ Automatic monitoring** with tunnel recovery
- **✅ Client IPv6 connectivity** (full internet access)
- **⚠️ UDM host limitation** documented (clients work perfectly)
- **UDM Pro gre0 kernel workaround** for compatibility
- **Persistent configuration** that survives reboots and UniFi OS updates
- **Built-in monitoring** with automatic recovery
- **VLAN support** for multiple network segments
- **Comprehensive logging** and troubleshooting tools

## 🏗️ Architecture

```
Internet ←→ GRE Endpoint ←→ GRE Tunnel (gre1) ←→ UDM Pro ←→ LAN Clients
```

- **GRE Interface:** `gre1` (UDM Pro kernel workaround for gre0)
- **Routed Prefix:** `/48` IPv6 subnet advertised to LAN
- **Router Advertisements:** Automatic client configuration via radvd
- **Firewall Rules:** IPv6 forwarding from VLANs to GRE tunnel

## 📋 Prerequisites

- UniFi Dream Machine Pro (UDM Pro)
- SSH access to UDM Pro (root user)
- Ansible control node (macOS/Linux)
- GRE tunnel account with assigned IPv6 prefixes
- UniFi Controller access (for disabling conflicting IPv6 services)

## 🚀 Quick Start - Complete Plug & Play Setup

### Prerequisites
- Ansible controller with SSH access to UDM Pro
- UDM Pro with WAN connectivity and SSH enabled
- Provider GRE tunnel service credentials

### Step 1: Configure ALL Sensitive Values (Single File)
```bash
# Clone repository
git clone <repository-url>
cd gre6-udm-pro

# Configure ALL sensitive values in ONE FILE
cp inventory/host_vars/udm-pro.yaml.example inventory/host_vars/udm-pro.yaml
vim inventory/host_vars/udm-pro.yaml  # Fill in your actual values
```

**All Required Values in inventory/host_vars/udm-pro.yaml:**
- `ansible_host`: Your UDM Pro IP address (usually 192.168.1.1)
- `gre_local4`: Your UDM Pro WAN IPv4 address
- `gre_remote4`: Your provider's GRE server IPv4  
- `gre_inner_local4`: Your inner IPv4 address
- `gre_inner_remote4`: Provider's inner IPv4 address
- `tun_local6`: Your tunnel IPv6 address
- `tun_remote6`: Provider's tunnel IPv6 address
- `routed_prefix`: Your routed IPv6 prefix

### Step 2: Configure Inventory (No Sensitive Data)
```bash
# Copy inventory template (no changes needed - IP comes from host_vars)
cp inventory/udm-pro-hosts.yaml.example inventory/udm-pro-hosts.yaml
# No editing required - all sensitive values come from inventory/host_vars
```

### Step 3: Deploy & Verify
```bash
# Run pre-flight checks (optional but recommended)
ansible-playbook playbooks/udm-pro-preflight-checks.yaml

# Deploy GRE IPv6 tunnel (fully automated)
ansible-playbook playbooks/udm-pro-install-gre6.yaml

# Verify deployment
ssh udm "ip addr show gre-ipv6"
ssh udm "ip -6 route show | grep -E '(default|YOUR_ROUTED_PREFIX)'"
```

**That's it!** Only ONE file (host_vars/udm-pro-gateway.yaml) contains all your sensitive data.

### 6. Verify Deployment

```bash
# Check tunnel status
ssh udm "ip addr show gre-ipv6"

# Check IPv6 routing
ssh udm "ip -6 route show | grep -E '(default|YOUR_ROUTED_PREFIX)'"

# Test tunnel endpoint connectivity
ssh udm "ping6 -c 3 YOUR_TUNNEL_REMOTE_IPV6"

# Check client connectivity (from your LAN device)
ping6 ipv6.google.com
```

## 🔧 Configuration

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `gre_local4` | Your UDM Pro WAN IPv4 | `YOUR_WAN_IP` |
| `gre_remote4` | Provider GRE server IPv4 | `YOUR_PROVIDER_IP` |
| `gre_inner_local4` | Your inner IPv4 address | `YOUR_INNER_IPV4/30` |
| `gre_inner_remote4` | Provider inner IPv4 address | `PROVIDER_INNER_IPV4/30` |
| `tun_local6` | Your tunnel IPv6 address | `YOUR_TUNNEL_IPV6/126` |
| `tun_remote6` | Provider tunnel IPv6 address | `PROVIDER_TUNNEL_IPV6/126` |
| `routed_prefix` | Your routed IPv6 prefix | `YOUR_ROUTED_PREFIX/48` |

### Optional Variables

- `vlans`: Configure VLAN interfaces for IPv6
- `dns_servers`: Custom IPv6 DNS servers  
- `monitor_interval`: Monitoring check frequency

## 🏛️ UniFi Controller Configuration

**Important:** Disable UniFi's built-in IPv6 services to prevent conflicts:

1. Access UniFi Controller (usually `https://192.168.1.1:8443`)
2. Go to **Settings → Networks → Your Network → IPv6 Settings**
3. Set **IPv6 Interface Type** to **"None"** or **"Disabled"**
4. Click **Apply Changes**
5. Wait for configuration to propagate

## 🔍 Troubleshooting

### Common Issues

#### 1. Client Gets "Network is down" or "No route to host"

**Cause:** IPv6 forwarding blocked by firewall or missing routes.

**Solution:**
```bash
# Check firewall rules
ansible udm-pro -i inventory/udm-pro-hosts.yaml -m shell -a "ip6tables -L UBIOS_LAN_WAN_USER -v -n"

# Restart setup script
ansible udm-pro -i inventory/udm-pro-hosts.yaml -m shell -a "/mnt/data/on_boot.d/10-gre6-tunnel.sh"
```

#### 2. IPv6 Addresses Marked as "Deprecated"

**Cause:** Router advertisements stopped or conflicting RAs.

**Solution:**
```bash
# Restart radvd
ansible udm-pro -i inventory/udm-pro-hosts.yaml -m shell -a "systemctl restart radvd"

# Check RA packets
ansible udm-pro -i inventory/udm-pro-hosts.yaml -m shell -a "timeout 10 tcpdump -i br72 -vvv 'icmp6 and ip6[40] == 134'"
```

#### 3. Tunnel Not Establishing

**Cause:** gre0 interface conflict or incorrect parameters.

**Solution:**
```bash
# Check gre0 status
ansible udm-pro -i inventory/udm-pro-hosts.yaml -m shell -a "ip addr show gre0"

# Verify logs
ansible udm-pro -i inventory/udm-pro-hosts.yaml -m shell -a "tail -20 /var/log/gre6-tunnel.log"
```

### Debug Commands

```bash
# Tunnel status
ip addr show gre1

# IPv6 routing
ip -6 route show

# Router advertisements
tcpdump -i br72 -vvv 'icmp6 and ip6[40] == 134'

# Firewall rules
ip6tables -L FORWARD -v -n
ip6tables -L UBIOS_LAN_WAN_USER -v -n

# Monitoring logs
tail -f /var/log/gre6-tunnel.log
```

## 📁 Project Structure

```
├── playbooks/                 # Ansible playbooks
│   ├── udm-pro-install-gre6.yaml    # Main deployment playbook
│   ├── udm-pro-preflight-checks.yaml # Pre-deployment validation
│   └── udm-pro-remove-gre6.yaml      # Cleanup playbook
├── roles/                     # Ansible roles
│   └── udm-pro-gre6/
│       ├── tasks/main.yaml          # Deployment tasks
│       ├── templates/               # Jinja2 templates
│       │   ├── gre6-setup.sh.j2
│       │   ├── gre6-monitor.sh.j2
│       │   └── radvd.conf.j2
│       └── handlers/main.yaml       # Event handlers
├── group_vars/                # Group variables
│   ├── udm-pro.yaml.example   # Example configuration
│   └── udm-pro.yaml           # Your actual configuration (gitignored)
├── inventory/                 # Ansible inventory
│   ├── udm-pro-hosts.yaml.example # Example inventory
│   └── udm-pro-hosts.yaml         # Your actual inventory (gitignored)
└── docs/                      # Documentation
    └── UDM-PRO-GRE0-WORKAROUND.md # Critical kernel workaround
```

## 🔒 Security Considerations

- **SSH Keys:** Use key-based authentication instead of passwords
- **Inventory Files:** Keep sensitive IP addresses in gitignored files
- **Configuration:** Store actual tunnel parameters in gitignored group_vars
- **Network Access:** Limit SSH access to management networks only

## 🔄 Maintenance

### Automatic Recovery

The monitoring script (`11-gre6-monitor.sh`) runs every 5 minutes and:
- Verifies tunnel interface status
- Checks IPv6 routing configuration
- Validates internet connectivity
- Automatically restarts tunnel if issues detected

### Manual Recovery

```bash
# Restart tunnel manually
/mnt/data/on_boot.d/10-gre6-tunnel.sh

# Check monitoring status
/mnt/data/on_boot.d/11-gre6-monitor.sh
```

### Updates

```bash
# Update configuration
ansible-playbook -i inventory/udm-pro-hosts.yaml playbooks/udm-pro-install-gre6.yaml

# Update only specific components
ansible-playbook -i inventory/udm-pro-hosts.yaml playbooks/udm-pro-install-gre6.yaml --tags radvd
```

## 🗑️ Removal

```bash
# Remove all configurations
ansible-playbook -i inventory/udm-pro-hosts.yaml playbooks/udm-pro-remove-gre6.yaml

# Manual cleanup (if needed)
ssh root@udm-pro "rm -f /mnt/data/on_boot.d/10-gre6-tunnel.sh /mnt/data/on_boot.d/11-gre6-monitor.sh"
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 Licence

This project is licensed under the Apache Licence - see the [LICENCE](LICENCE) file for details.

## 🙏 Acknowledgments

- **UniFi Community** for UDM Pro documentation and insights
- **IPv6 deployment guides** and networking best practices

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/winnall/UDM-Pro-GRE-IPv6-Tunnel/issues)
- **Documentation:** Complete installation and troubleshooting guides

---

⚠️ **Important:** Read the [UDM-PRO-GRE0-WORKAROUND.md](docs/UDM-PRO-GRE0-WORKAROUND.md) documentation before deployment. The UDM Pro kernel has a specific gre0 interface limitation that this project addresses.
