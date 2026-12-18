[ภาษาไทย](README.md) | [English](README.en.md)

# Captive Portal & Central Authentication Lab (pfSense + FreeRADIUS + PostgreSQL)

A VMware Workstation lab demonstrating Captive Portal-based Network Access Control (NAC) integrated with centralized AAA (**Authentication, Authorization, Accounting**). It covers network segmentation, password hashing, database audit logging, and live RADIUS packet inspection with Wireshark.

---

## Project Goals
1. **Restrict Internet Access Before Login:** Devices on the Client/Guest subnet cannot reach the Internet until authenticated through the pfSense Captive Portal.
2. **Centralized Authentication (RADIUS + PostgreSQL):** Validate credentials via RADIUS (`UDP 1812`) against a PostgreSQL backend:
   - Valid credentials -> `Access-Accept` (Internet access granted)
   - Invalid or unknown credentials -> `Access-Reject` (access denied)
3. **Accounting & Audit Logging:** Record authentication attempts (`radpostauth`) along with session duration and traffic volume (`radacct`) via RADIUS Accounting (`UDP 1813`).

---

## Network Topology

The topology separates clients from the authentication server across distinct subnets so unauthenticated hosts cannot directly reach the RADIUS or PostgreSQL services:

![Network Topology](screenshots/00-network-topology.png)

### Lab VMs & IP Plan
| Host / Network | OS / Role | VMware Network | IP Address |
| :--- | :--- | :--- | :--- |
| **VM1-pfSense** | pfSense CE 2.7.2 (Router, DHCP, DNS, Captive Portal) | `VMnet8` (WAN)<br/>`VMnet3` (LAN)<br/>`VMnet4` (OPT1) | WAN: NAT DHCP<br/>LAN: `192.168.10.1/24`<br/>OPT1: `192.168.20.1/24` |
| **VM2-AuthServer** | Ubuntu Server 26.04.1 (FreeRADIUS 3.2.8 + PostgreSQL 18) | `VMnet4` (Host-Only) | `192.168.20.10/24` |
| **VM3-Client** | Ubuntu Desktop 26.04.1 (Client test machine) | `VMnet3` (Host-Only) | `192.168.10.20 - .220` |

---

## Authentication & Accounting Flow
1. **VM3 (Client)** connects to the LAN segment and receives an IP address and DNS (`192.168.10.1`) from pfSense.
2. When accessing HTTP (e.g., `http://neverssl.com`), pfSense redirects unauthenticated traffic to the **Captive Portal** login page.
3. On login, pfSense sends a RADIUS **`Access-Request`** (`UDP 1812`, **`PAP`**) to **VM2 (FreeRADIUS)** authenticated by a **Shared Secret**.
4. **FreeRADIUS** queries `radcheck` in **PostgreSQL** and verifies the password against the stored **`bcrypt`** hash and salt.
5. On match, FreeRADIUS returns **`Access-Accept`** (logged in `radpostauth`), pfSense opens access for the client, and sends periodic **`Accounting-Request`** packets (`UDP 1813`) stored in `radacct`.

---

## Security Highlights
- **Password Hashing (`bcrypt $2b$12$` + Salt):** Passwords are stored as salted `bcrypt` hashes via `Crypt-Password` rather than plaintext. *(Note: Because `bcrypt` is a one-way hash, this setup uses **`PAP`** in the Captive Portal and does not directly support `CHAP` or `MS-CHAPv2`, which require cleartext or NT hashes.)*
- **Network Segmentation:** Isolates the Client subnet (`192.168.10.0/24`) from the Auth Server subnet (`192.168.20.0/24`) to prevent direct access to RADIUS and PostgreSQL.
- **Shared Secret & Encrypted AVP:** Uses a RADIUS shared secret between pfSense and FreeRADIUS to authenticate requests and obfuscate the `User-Password` AVP in transit.
- **Least-Privilege DB User:** Uses a dedicated `radius` database role limited to the `radius` database instead of `postgres`.
- **Basic Brute-Force Mitigation:** Configures `reject_delay = 1s` in FreeRADIUS to slow repeated failed authentication attempts.

---

## Key Troubleshooting Notes
1. **Cannot access pfSense WebGUI on `192.168.20.1` (`ERR_CONNECTION_REFUSED`):**
   - *Cause:* Enabling the VMware host virtual adapter on `VMnet4` (`192.168.20.0/24`) assigned `192.168.20.1` to Windows, colliding with pfSense `OPT1`.
   - *Fix:* Changed the Windows `VMnet4` adapter IP to `192.168.20.254` and updated the `OPT1` firewall rule source to `OPT1 subnets`.
2. **Ubuntu Server installation failed at `dracut: Generating /boot/initrd.img`:**
   - *Cause:* A 15 GB virtual disk with LVM left only ~6.5 GB for `/`.
   - *Fix:* Expanded `VM2`'s virtual disk to `25 GB`.
3. **Client showed `Server Not Found` / slow Captive Portal redirect:**
   - *Cause:* DHCP distributed `8.8.8.8`, which was blocked prior to Captive Portal login, while DNS Resolver defaulted to root hints.
   - *Fix:* Set DHCP DNS to `192.168.10.1` (pfSense) and enabled `Forwarding Mode` under `Services -> DNS Resolver`.

---

## Verification Gallery
- **VMware Virtual Network (`VMnet3` & `VMnet4`):** [01-vmware-network.png](screenshots/01-vmware-network.png)
- **pfSense Auth Server & Captive Portal:** [02-Authentication-Servers-AAA.png](screenshots/02-Authentication-Servers-AAA.png) / [03-pfsense-captive-config.png](screenshots/03-pfsense-captive-config.png)
- **PostgreSQL `bcrypt` Hashes (`radcheck`):** [04-postgresql-bcrypt.png](screenshots/04-postgresql-bcrypt.png)
- **Captive Portal Reject vs Accept:** [05-captive-portal-reject.png](screenshots/05-captive-portal-reject.png) / [06-captive-portal-accept.png](screenshots/06-captive-portal-accept.png)
- **PostgreSQL Auth & Accounting Logs (`radpostauth` / `radacct`):** [07-postgresql-logs.png](screenshots/07-postgresql-logs.png)
- **Wireshark RADIUS Packet Capture:** [08-wireshark-radius.png](screenshots/08-wireshark-radius.png)
