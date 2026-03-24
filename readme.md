# Zero Trust NGFW Stack 🛡️

A self-hosted, enterprise-grade Zero Trust Network architecture with Next-Gen Firewall (NGFW), high-performance VPN, and Endpoint Security (SIEM) using **OPNsense**, **WireGuard**, and **Wazuh** on **AWS**.

---

## 🌟 Key Features

- **🚀 Performance-First VPN**: WireGuard integration for ultra-fast, encrypted tunneling with minimal overhead.
- **🧱 Next-Gen Firewall**: OPNsense provides deep packet inspection, stateful firewalling, and outbound NAT.
- **🚫 Centralized DNS Filtering**: Block millions of malicious domains, ads, and time-wasted sites via Unbound DNS.
- **🛡️ SIEM & Endpoint Protection**: Wazuh agents monitor all activity, detect threats, and scan for vulnerabilities.
- **🔌 USB Control & Auditing**: Monitor and block unauthorized USB Mass Storage devices across your fleet.
- **☁️ Automated Multi-User Scaling**: Support for 10–50+ users with easy key rotation and centralized policy management.
- **🔄 Infrastructure as Code**: Fully reproducible AWS environment using Terraform and Ansible.
- **📊 Real-time Monitoring**: Centralized logging and alerting for all network and host-level security events.

---

## 🗺️ Architecture & Traffic Flow

The stack leverages a hub-and-spoke model where the OPNsense instance is the central security hub for all endpoints.

```mermaid
graph TD
    subgraph "User Devices (Remote)"
        U1[Laptop / PC]
        U2[Mobile Phone]
        A1[Wazuh Agent]
    end

    subgraph "AWS Cloud (VPC)"
        subgraph "Public Subnet (10.0.1.0/24)"
            OPN[OPNsense Firewall]
            WG[WireGuard VPN Server]
        end
        
        subgraph "Private Subnet (10.0.2.0/24)"
            WAZ[Wazuh SIEM Server]
        end
        
        IGW[AWS Internet Gateway]
    end

    %% Traffic Routing
    U1 -- "Encrypted VPN Tunnel" --> WG
    U2 -- "Encrypted VPN Tunnel" --> WG
    WG -- "Decrypted Traffic" --> OPN
    OPN -- "DNS Filtering / DPI" --> IGW
    IGW -- "Clean Web Access" --> Internet((Internet))

    %% Security Monitoring Flow
    A1 -- "SIEM Logs (1514/1515)" --> WG
    WG -- "Internal Routing" --> WAZ
    OPN -- "Syslog Forwarding" --> WAZ
```

### Traffic Routing Logic
1. **VPN Ingress**: All remote device traffic is forced through the WireGuard tunnel to OPNsense.
2. **DNS Resolution**: OPNsense intercepts DNS requests, applying blocklists *before* any connection is made.
3. **Firewall Inspection**: Traffic is matched against granular rules (e.g., restricted access to internal Wazuh dashboard).
4. **Outbound NAT**: Clean traffic is routed to the internet through the AWS Internet Gateway.
5. **SIEM Telemetry**: Encrypted logs from agents are routed to the central Wazuh server for real-time threat analysis.

---

## 📦 Project Structure

```text
zero-trust-ngfw-stack/
├── .github/workflows/    # CI/CD: Automated Terraform Deployment
├── terraform/           # Infrastructure as Code (AWS VPC, EC2, SG)
├── ansible/             # Automated Provisioning (OPNsense Tools, Wazuh)
├── scripts/             # Admin Utilities (New User scripts, USB Control)
├── configs/             # Configuration Templates (WireGuard, Firewall Rules)
├── docs/                # In-depth Architecture & Implementation Guides
└── README.md            # Getting Started & Overview
```

---

## 🚀 Quick Deployment Guide

### 1. Provision Infrastructure
Configure your AWS credentials and deploy the VPC core:
```bash
cd terraform
terraform init
terraform apply
```

### 2. Provision Software
Update `ansible/inventory.ini` with your new server IPs:
```bash
cd ansible
ansible-playbook -i inventory.ini playbook.yml
```

### 3. Add Users
Generate a VPN configuration for a new user:
```bash
cd scripts
./add_user_wireguard.sh "developer-pc"
```

---

## 🛠️ Security & Maintenance

- **Automated Deployments**: Use the included GitHub Actions workflow for manual `plan` and `apply` CI/CD.
- **Restricted Management**: SSH and Web GUI access are strictly restricted to your public IP via AWS Security Groups.
- **Continuous Auditing**: Wazuh automatically scans for software vulnerabilities (CVEs) on all connected devices.
- **Maintenance Schedule**: Monthly firmware updates and configuration backups are documented in `docs/maintenance.md`.

---

## 📄 License
This project is licensed under the MIT License.

## 🤝 Contributing
Contributions are welcome! Please see the [Implementation Guide](docs/implementation_guide.md) for architectural details.
