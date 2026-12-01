# Lab 3: Azure Virtual Network Segmentation & NSG Micro-Segmentation

## Executive Summary
This project demonstrates the design, deployment, and packet-level validation of a segmented two-tier Azure Virtual Network (`10.30.0.0/16`) in **Central India**. By binding Network Security Groups (`nsg-web` and `nsg-app`) directly at the subnet boundary rather than individual network interfaces, the architecture isolates the private application tier from direct internet access and overrides Azure's default intra-VNet allow rule (`AllowVnetInBound`, Priority `65000`) with an explicit deny rule (`Priority 4000`).

---

## Architecture Overview

```text
                        [ Internet / Admin Workstation ]
                                       │
                        TCP 80 (Any)   │   TCP 22 (Admin IP /32)
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  Virtual Network: vnet-lab3-ci (10.30.0.0/16) — Central India                │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Subnet: snet-web (10.30.1.0/24)  |  NSG: nsg-web                      │  │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │  │
│  │  │  vm-web (10.30.1.4) + Standard Public IP (vm-web-ip)             │  │  │
│  │  │  Ubuntu 24.04 LTS (x64) | Nginx Web Frontend (80) + Jump Host    │  │  │
│  │  └──────────────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────┬────────────────────────────────────┘  │
│                                      │                                       │
│               TCP 8080 (Allow: 100)  │  TCP 22 (Allow: 110)                  │
│               All Other VNet Traffic │  (Deny: 4000 — Overrides 65000)       │
│                                      ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │  Subnet: snet-app (10.30.2.0/24)  |  NSG: nsg-app                      │  │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │  │
│  │  │  vm-app (10.30.2.4) | No Public IP (Private-Only Tier)           │  │  │
│  │  │  Ubuntu 24.04 LTS (Arm64) | Python HTTP Service (Port 8080)      │  │  │
│  │  └──────────────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Resource & IP Addressing Inventory

| Resource Name | Resource Type | Tier / Scope | Private IP | Public IP | Role & Configuration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `rg-lab3-networking-ci` | Resource Group | Region (`Central India`) | — | — | Logical deployment and FinOps teardown boundary |
| `vnet-lab3-ci` | Virtual Network | `10.30.0.0/16` | — | — | Core private address space (`65,536` IPs) |
| `snet-web` | Subnet | Public-facing tier | `10.30.1.0/24` | — | Hosts internet-facing web server and SSH jump host |
| `snet-app` | Subnet | Private-only tier | `10.30.2.0/24` | — | Isolated backend tier with zero public IP exposure |
| `nsg-web` | Network Security Group | Bound to `snet-web` | — | — | Filters north-south HTTP (`80`) and admin SSH (`22`) |
| `nsg-app` | Network Security Group | Bound to `snet-app` | — | — | Enforces east-west micro-segmentation from `snet-web` |
| `vm-web` | Virtual Machine | `snet-web` | `10.30.1.4` | Standard Static | Ubuntu 24.04 LTS running Nginx on TCP `80` |
| `vm-app` | Virtual Machine | `snet-app` | `10.30.2.4` | **None** | `Standard_D2pls_v6` (Arm64) running HTTP listener on `8080` |

---

## Phase 1: Virtual Network & Subnet Segmentation

Provisioned `vnet-lab3-ci` with a `/16` CIDR block (`10.30.0.0/16`) and carved out two non-overlapping `/24` subnets (`snet-web` and `snet-app`) to separate public-facing ingress from internal application workloads.

* **ARM Template Export:** [`phase1-vnet-codeview.json`](./phase1-vnet-codeview.json)

![VNet Address Space and Subnets](./screenshots/01-vnet-ip-subnets.png)
![Verified Subnets Configuration](./screenshots/02-vnet-subnets-verified.png)

---

## Phase 2: Network Security Groups & Subnet Boundary Enforcement

Configured two dedicated Network Security Groups and attached them directly at the **subnet level** rather than individual NICs so every current and future host deployed into either tier inherits uniform firewall policies automatically.

### 1. Web Tier Perimeter (`nsg-web` → `snet-web`)
* **ARM Template Export:** [`phase2-nsg-web.json`](./phase2-nsg-web.json)

| Priority | Rule Name | Source | Destination | Port / Protocol | Action | Security Intent |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **100** | `Allow-SSH-MyIP` | `<Admin-Public-IP>/32` | `Any` | `22` / TCP | **Allow** | Restricts administrative SSH strictly to workstation IP |
| **110** | `Allow-HTTP-Internet` | `Internet` | `Any` | `80` / TCP | **Allow** | Permits public HTTP traffic to Nginx web frontend |
| **65500** | `DenyAllInBound` | `Any` | `Any` | `Any` | **Deny** | Azure default implicit deny for all other external traffic |

![nsg-web Inbound Rules](./screenshots/03-nsg-web-rules.png)

### 2. Application Tier Micro-Segmentation (`nsg-app` → `snet-app`)
* **ARM Template Export:** [`phase2-nsg-app.json`](./phase2-nsg-app.json)

| Priority | Rule Name | Source | Destination | Port / Protocol | Action | Security Intent |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **100** | `Allow-App8080-From-WebSubnet` | `10.30.1.0/24` | `Any` | `8080` / TCP | **Allow** | Permits application requests exclusively from `snet-web` |
| **110** | `Allow-SSH-From-WebSubnet` | `10.30.1.0/24` | `Any` | `22` / TCP | **Allow** | Enables bastion SSH management jump from `vm-web` |
| **4000** | `Deny-Other-VNet-Inbound` | `VirtualNetwork` | `Any` | `Any` | **Deny** | Overrides Azure's default `AllowVnetInBound` (`65000`) |

![nsg-app Inbound Rules](./screenshots/04-nsg-app-rules.png)
![NSG Subnet Associations](./screenshots/05-vnet-subnets-nsg-attached.png)

---

## Phase 3: Two-Tier Compute Provisioning

Deployed `vm-web` (`10.30.1.4`) into `snet-web` with a Standard Public IP for external web delivery and SSH bastion access, and deployed `vm-app` (`10.30.2.4`) into `snet-app` with **no Public IP** and no NIC-level NSG so traffic is governed strictly by `nsg-app`.

![Web Tier VM Overview](./screenshots/06-vm-web.png)
![Private App Tier VM Overview](./screenshots/07-vm-app.png)
![VNet Connected Devices](./screenshots/08-vnet-connected-devices.png)

---

## Phase 4: End-to-End North-South & East-West Traffic Validation

Validated all inbound and lateral security boundaries using live packet tests across both tiers:

1. **North-South Public Web Ingress (`TCP 80` → Allow):**
   * Installed Nginx on `vm-web` (`10.30.1.4`) and verified browser access over `vm-web-ip` (`HTTP 200 OK`), confirming `Allow-HTTP-Internet` (`Priority 110`).
2. **Bastion SSH Jump (`TCP 22` → Allow):**
   * Connected from local Windows PowerShell to `vm-web` (`nsg-web` Priority `100`), then jumped via private IP to `vm-app` (`10.30.2.4`), confirming `Allow-SSH-From-WebSubnet` (`nsg-app` Priority `110`).
3. **Authorized East-West Application Flow (`TCP 8080` → Allow):**
   * Started a detached Python HTTP listener on `vm-app:8080` and tested connectivity from `vm-web`:
```bash
curl -I [http://10.30.2.4:8080](http://10.30.2.4:8080)
# Output: HTTP/1.0 200 OK
```
4. **Unauthorized Lateral Movement (`TCP 8081` → Silent Drop):**
   * Probed an unapproved port from `vm-web` against `vm-app`:
```bash
nc -zv -w 3 10.30.2.4 8081
# Output: nc: connect to 10.30.2.4 port 8081 (tcp) timed out: Operation now in progress
```
   * Proves `Deny-Other-VNet-Inbound` (`Priority 4000`) silently drops unapproved intra-VNet traffic before it reaches Azure's default `AllowVnetInBound` (`65000`) rule.
5. **Effective Security Rules Audit:**
   * Audited `vm-app489` NIC **Effective security rules** to verify merged subnet inheritance of priorities `100`, `110`, and `4000`.

![Public HTTP 80 Validation](./screenshots/09-web-tier-http-validation.png)
![East-West NSG Filtering Proof](./screenshots/10-nsg-east-west-validation.png)
![Effective Security Rules on vm-app NIC](./screenshots/11-vm-app-effective-rules.png)

---

## Phase 5: Troubleshooting & FinOps Cost Governance (`$0.00` Steady-State)

### Engineering & Troubleshooting Highlights
* **SKU Capacity & Cross-Architecture Adaptation:** Encountered `AllocationFailed` on x64 `Standard_D2als_v7` and Spot vCPU quota limits in `Central India` during `vm-app` provisioning. Pivoted the private application tier to **Arm64 (`Standard_D2pls_v6`)**, validating multi-architecture Linux workload deployment at a lower hourly rate (`$0.0408/hr`).
* **Dependent Sub-Resource Cleanup:** Resolved `NicInUse` conflicts during VM reprovisioning by removing the failed compute parent object prior to network interface cleanup.

### FinOps Teardown Verification
* Kept compute nodes active strictly during the ~30-minute deployment and validation window (`< $0.03` USD total runtime cost).
* Deleted the entire resource group (`rg-lab3-networking-ci`) immediately after capturing validation evidence and confirmed **0 orphaned Managed Disks** and **0 unattached Standard Public IPs** remain in the subscription.

---

## Repository Structure

```text
azure-networking-vnets-subnets/
├── README.md
├── phase1-vnet-codeview.json                    # Sanitized ARM JSON export for vnet-lab3-ci & subnets
├── phase2-nsg-app.json                          # Sanitized ARM JSON export for nsg-app micro-segmentation rules
├── phase2-nsg-web.json                          # Sanitized ARM JSON export for nsg-web perimeter rules
└── screenshots/
    ├── 01-vnet-ip-subnets.png                   # VNet address space (10.30.0.0/16) & initial subnets
    ├── 02-vnet-subnets-verified.png             # Verified snet-web & snet-app CIDR allocations
    ├── 03-nsg-web-rules.png                     # Inbound security rules for nsg-web (Priorities 100, 110)
    ├── 04-nsg-app-rules.png                     # Inbound security rules for nsg-app (Priorities 100, 110, 4000)
    ├── 05-vnet-subnets-nsg-attached.png         # Subnet-level NSG associations
    ├── 06-vm-web.png                            # Web tier VM overview (redacted IP & Subscription ID)
    ├── 07-vm-app.png                            # Private Arm64 app tier VM overview (no Public IP)
    ├── 08-vnet-connected-devices.png            # Connected NICs showing 10.30.1.4 & 10.30.2.4
    ├── 09-web-tier-http-validation.png          # External HTTP 200 validation on Nginx web tier
    ├── 10-nsg-east-west-validation.png          # Terminal proof: TCP 8080 (200 OK) vs TCP 8081 (Timed out)
    └── 11-vm-app-effective-rules.png            # Evaluated effective security rules on NIC vm-app489
```
