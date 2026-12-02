# Migration from ZeroTier to Tailscale

## ✨ Objective

Replace the whole ZeroTier network by Tailscale, with secure routing through a subnet router configured on the PVE (Proxmox) server.

---

## 🌐 Infrastructure

### Main Tailscale router:

* **Name**: `pve`
* **Local IP**: `192.168.10.201`
* **Role**: Subnet router
* **Commands run**:

```bash
tailscale up --advertise-routes=192.168.1.0/24,192.168.192.0/24
```

* **Tailscale IP**: 100.xxx.xxx.xxx

### Routed subnets:

* `192.168.1.0/24`: Main network (Docker, Proxmox, VMs)
* `192.168.192.0/24`: Existing ZeroTier network

---

## 🛠️ Tailscale installation procedure (Linux)

> ⚠️ **Important remarks**:
>
> In some cases, `tailscaled` does not start automatically (especially in an unprivileged LXC): it must then be started manually with `--tun=userspace-networking`
> It may be necessary to delete the socket `/var/run/tailscale/tailscaled.sock` manually if a previous process failed
> A custom SSH port (e.g. non-standard on MikroTik) can block the `scp` transfer if badly configured
> Some `.npk` files (MikroTik) are not compatible depending on the architecture (`arm` vs `arm64`)

On each Debian/Ubuntu/DietPi/Docker-based machine:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

### For an unprivileged LXC:

```bash
tailscaled --tun=userspace-networking --socks5-server=localhost:1055 &
tailscale up
```

### For a privileged LXC or a full VM:

```bash
systemctl enable --now tailscaled
tailscale up
```

Once connected, the authentication is done through the provided link (`https://login.tailscale.com/auth?...`).

---

## 🚀 Machines migrated to Tailscale

| Machine | Type | Tailscale IP | SSH access | Tailscale installed |
| ------------------ | ---------- | --------------- | --------- | ------------------- |
| `macbookpro` | Mac M1 | 100.xxx.xxx.xxx | Yes | Yes |
| `pve` | Proxmox | 100.xxx.xxx.xxx | Yes | Yes (subnet router) |
| `omv` | Debian LXC | 100.xxx.xxx.xxx | Yes | Yes |
| `pbs` | Debian LXC | 100.xxx.xxx.xxx | Yes | Yes |
| `jellyfin` | Debian LXC | 100.xxx.xxx.xxx | Yes | Yes (userspace) |
| `plex` | Debian LXC | 100.xxx.xxx.xxx | Yes | Yes (userspace) |
| `docker-ptr` | Debian LXC | 100.xxx.xxx.xxx | Yes | Yes (userspace) |
| `gcm` | Debian LXC | 100.xxx.xxx.xxx | Yes | Yes (userspace) |
| `zmd` | Debian LXC | 100.xxx.xxx.xxx | Yes | Yes |
| `samsung-sm-f731b` | Mobile | 100.xxx.xxx.xxx | - | Yes (Android app) |
| `win11` | Windows | 100.xxx.xxx.xxx | Yes | Yes |

---

## 💔 ZeroTier: disabled machines

| Machine | Action performed |
| ------------ | ------------------ |
| `macbookpro` | ZT removed |
| `pve` | ZT removed |
| `omv` | ZT removed |
| `pbs` | ZT removed |
| `jellyfin` | ZT removed |
| `plex` | ZT removed |
| `docker-ptr` | ZT removed |
| `gcm` | ZT removed |
| `zmd` | ZT removed |
| `zflip5` | ZT app uninstalled |
| `win11` | ZT removed |

---

## 🚫 ZeroTier: remaining machines to clean

**None.**

> The MikroTik router `MK` was deliberately left aside (abandoned).

---

## 🧪 Terminal access through Tailscale

* From the MacBook:

  ```bash
  ssh root@<ip_tailscale_machine>
  ```
* Example:

  ```bash
  ssh root@100.xxx.xxx.xxx  # plex
  ```

---

**The migration of the whole infrastructure from ZeroTier to Tailscale was completed successfully: the network is now safer, centralized, simple to maintain and accessible from any authorized device.**
