# 878-OpenWRT-Ansible-Python

## Title  
**Why Python Cannot Be Used on OpenWRT for Ansible, and the Correct Automation Model**

## Status  
Authoritative technical note for cross-LLM use.

---

## 1. Overview

OpenWRT is not a general-purpose Linux distribution.  
It is a compact, musl-based embedded OS optimised for routers, with busybox utilities and minimal storage.  

Because of these design constraints, **Python cannot be installed in a meaningful or reliable way**, and **Ansible cannot run on OpenWRT itself**.

Ansible must always execute **from a controller** (macOS, Ubuntu, Debian, RPi), while OpenWRT is treated as a **managed node** accessed via SSH.

---

## 2. Why Python is not viable on OpenWRT

Python requires a full standard library, proper system utilities, and significant disk space.  
OpenWRT lacks all of these:

- Only very small `python3-light` packages exist  
- Many standard Python modules are missing  
- `pip` installation is effectively impossible  
- Flash exhaustion or corruption risk is high  
- Busybox does not provide the POSIX behaviours Ansible relies on  
- Even with Python installed, **Ansible will not run** due to missing dependencies and incorrect environment

Thus installing Python on OpenWRT is technically fragile and strategically misguided.

---

## 3. Correct method: run Ansible on the controller, *target* OpenWRT via SSH

Ansible is not designed to run on constrained devices.  
Instead, the controller uses:

- `raw`  
- `command`  
- `shell`  
- dedicated OpenWRT modules from the collection `openwrt.openwrt`  

These modules communicate through plain SSH and **require no Python on the target**.

Example actions:

```
# Install a package
- openwrt.openwrt.opkg:
    name: tcpdump
    state: present
```

```
# Modify UCI settings
- openwrt.openwrt.uci:
    command: set
    key: network.wan.proto
    value: dhcp
```

These interactions work reliably and survive firmware upgrades, reimages, and configuration resets.

---

## 4. Installing Python anyway (not recommended)

You *can* try:

```
opkg update
opkg install python3 python3-stdlib python3-light python3-pip
```

But:

- You will exhaust flash  
- Dependencies will be missing  
- `pip` will be unusable  
- Firmware upgrades will break the installation  
- Ansible **still will not run**  

This path offers no practical benefit.

---

## 5. Recommended setup for automation

### 5.1 Install the OpenWRT collection on the Ansible controller

```
ansible-galaxy collection install openwrt.openwrt
```

### 5.2 Use SSH + OpenWRT-aware modules  
No agent, no Python, no special RPC layer.

### 5.3 Keep OpenWRT clean  
Avoid heavy packages, custom interpreters, or stray binaries.  
Your NanoPi R2S must remain predictable, small, easy to back up, and robust.

---

## 6. TL;DR Conclusion

- Python on OpenWRT → **not viable**  
- Ansible on OpenWRT → **impossible**  
- Correct workflow → **run Ansible externally** and use SSH with OpenWRT modules  

This approach is standard industry practice and fully compatible with your 878 Network architecture, where OpenWRT routers remain lightweight, appliance-like endpoints.
