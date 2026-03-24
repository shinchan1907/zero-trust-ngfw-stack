# Implementation Guide: Self-Hosted Zero Trust Security System

This guide provides a comprehensive, step-by-step roadmap for building a secure, centralized network architecture using OPNsense, WireGuard, Wazuh, and AWS.

---

## 1. Overview

### What is this system?
This system creates a "Virtual Private Cloud" where all your users, regardless of their physical location, connect to a central security hub. Every bit of data they send to the internet is inspected, filtered, and logged by a professional-grade firewall.

### Why these components?
- **AWS (The Foundation)**: Provides a global, reliable, and scalable home for your security servers.
- **OPNsense (The Guard)**: An open-source firewall that acts as the entry and exit point for all traffic. It blocks bad websites and prevents unauthorized access.
- **WireGuard (The Tunnel)**: A modern, high-speed encryption technology that creates a private "tunnel" between a user's device and the OPNsense firewall.
- **Wazuh (The Watchman)**: A security monitoring platform that stays on user devices to watch for threats like malware, unauthorized USB usage, or suspicious system changes.

---

## 2. Architecture

### Network Layout
- **Virtual Private Cloud (VPC)**: A private digital bubble on AWS (e.g., address 10.0.0.0/16).
- **Public Subnet**: A section of the VPC connected to the internet. This is where **OPNsense** lives so it can talk to users.
- **Private Subnet**: A hidden section of the VPC. This is where the **Wazuh Server** lives, protected from the open internet.

### Data Flow
1. **The User**: Connects their device (laptop/phone) to the WireGuard VPN.
2. **The Tunnel**: All user traffic is encrypted and sent to the AWS OPNsense instance.
3. **The Firewall**: OPNsense decrypts the traffic, checks it against your "Allowed" list (e.g., no social media during work), and then sends it out to the internet.
4. **The Response**: Data comes back from the internet to OPNsense, is checked again, and sent back through the encrypted tunnel to the user.
5. **The Monitoring**: Simultaneously, the Wazuh agent on the user’s device sends security "heartbeats" and logs to the Wazuh server over the same VPN.

---

## 3. Prerequisites

### Accounts & Access
- **AWS Account**: A valid account with billing set up (Free Tier is often sufficient for initial testing).
- **Domain Name (Optional)**: Useful for giving your VPN a friendly name (e.g., vpn.yourcompany.com).

### Tools & Knowledge
- **Basic Networking**: Understanding terms like IP address, Subnet, and Port.
- **AWS Management Console**: Familiarity with launching instances and managing security groups.
- **SSH Client**: A tool like PuTTY or a Terminal to log into your servers for the initial setup.

---

## 4. Deployment Plan (Step-by-Step)

### Step 1: AWS Infrastructure Setup
1. Create a new **VPC** with two subnets: one Public and one Private.
2. Launch an **Internet Gateway** and attach it to your VPC.
3. Set up **Security Groups**:
   - One for OPNsense: Allow UDP port 51820 (VPN) and restricted HTTPS/SSH access.
   - One for Wazuh: Allow ports 1514 and 1515 only from within the VPC.

### Step 2: Firewall Deployment (OPNsense)
1. Launch an OPNsense instance (using a Marketplace AMI) in the **Public Subnet**.
2. Assign an **Elastic IP** to the instance so its address never changes.
3. Log into the OPNsense Web interface via its Public IP.
4. Complete the Setup Wizard: Configure the timezone, set a strong admin password, and ensure the WAN interface is active.

### Step 3: VPN Setup (WireGuard)
1. Install the **WireGuard plugin** through the OPNsense firmware manager.
2. Create a "Local" configuration: This defines your VPN server's identity.
3. Define the VPN IP range (e.g., 10.10.0.1/24) that users will occupy.
4. Create a "Tunnel" firewall rule to allow traffic from the VPN network to the internet.

### Step 4: Wazuh Deployment
1. Launch a Linux instance (e.g., Ubuntu) in the **Private Subnet**.
2. Run the Wazuh installation process (all-in-one).
3. Access the **Wazuh Dashboard** by routing your local browser through the OPNsense VPN (once established) since the Wazuh server is hidden in the private subnet.

### Step 5: User Onboarding Process
1. Generate a unique "Peer" configuration for the user in OPNsense.
2. Provide the user with a configuration file or QR code for their WireGuard app.
3. Install the **Wazuh Agent** on the user's device and link it to the Wazuh server IP.

---

## 5. Features Implementation

### Website Blocking
In OPNsense, use the **Unbound DNS** service. You can enable "DNS Blacklists" which automatically block millions of known malicious, adult, or time-wasting domains.

### User-Based Access Control
Assign static IP addresses to specific users within the VPN. Then, create firewall rules that allow "User A" to access the production database but restrict "User B" to only basic web browsing.

### USB Monitoring
Wazuh agents watch the "System" logs of the device. When a USB storage device is plugged in, the agent captures the event (including Serial Number and User) and sends an alert to the central dashboard.

### USB Blocking (Conceptual)
This is achieved by deploying a policy/script via Wazuh or Group Policy that changes the device's registry settings to disable the "USB Storage" driver. Wazuh monitors if anyone tries to re-enable it.

### Logging and Alerting
Wazuh collects logs from both the Firewall (via Syslog) and the User Devices. You can set up email or chat alerts for "Level 10" events (e.g., multiple failed logins or a detected virus).

---

## 6. User Management

- **Adding a User**: Create a new "Peer" in OPNsense WireGuard settings, generate their keys, and export their config. In Wazuh, the agent will "discover" and register the new device once installed.
- **Removing a User**: Delete or "Disable" the Peer in OPNsense. This immediately kills their tunnel. Uninstall the Wazuh agent to stop billing/monitoring for that device.
- **Assigning Restrictions**: Use OPNsense **Aliases** to group IP addresses (e.g., "HR Team"). Apply firewall rules to the Alias rather than individual IPs for easier management.

---

## 7. Maintenance Plan

- **Daily**: Check the Wazuh "Alerts" dashboard for critical system events.
- **Weekly**: Review OPNsense traffic reports to see if any new "bad" sites are appearing that should be blocked.
- **Monthly**:
  - Run **Firmware Updates** on OPNsense via the Web GUI.
  - Update any underlying Server Operating Systems (Wazuh server).
  - Perform a **Backup** of the OPNsense configuration and Wazuh database.

---

## 8. Debugging & Troubleshooting

- **VPN Not Connecting**: Check if the user's internet is blocking UDP (try a different network). Ensure the OPNsense Elastic IP is correct.
- **No Internet After VPN**: Verify that "Outbound NAT" is enabled in OPNsense so the VPN traffic can "exit" to the AWS internet.
- **Website Blocking Not Working**: Ensure the user’s device is using the OPNsense VPN as its ONLY DNS server. If they use Google DNS manually, the block is bypassed.
- **Wazuh Agent Not Reporting**: Confirm the agent is "Active" in the device services. Check if the VPN tunnel is up (the agent cannot talk to the server without it).
- **High Latency**: Check the CPU usage on the OPNsense instance. If it's hitting 100%, upgrade to a larger AWS instance type.

---

## 9. Performance & Scaling

- **Performance**: WireGuard is extremely efficient. A small instance (t3.small) can easily handle 10-20 users with standard web traffic.
- **When to Upgrade**: If the OPNsense dashboard shows consistently high "States" usage or Memory is above 80%.
- **Scaling Users**: Simply add more "Peers." For more than 50 users, consider a "High Availability" setup with two firewall instances or moving to a higher performance AWS instance class (e.g., C or M series).

---

## 10. Security Best Practices

- **Access Control**: Use "Least Privilege" – block everything by default and only open specific ports.
- **Network Hardening**: Disable the OPNsense web GUI on the public WAN; only allow access from the internal VPN network.
- **Key Rotation**: Change VPN private/public keys for all users once a year.
- **Monitoring Strategy**: Focus on "Anomalies." If a user starts downloading 100GB of data at 3 AM, your system should trigger an alert.

---

## 11. Limitations

- **Hardware Dependency**: The security is only as good as the user's device. If the device is physically stolen and unlocked, the VPN can hide malicious activity.
- **AWS Costs**: While optimized, you still pay for "Data Transfer Out" (egress fees) which can grow with many active users.
- **Trade-offs**: Unlike expensive enterprise tools (like Zscaler or Palo Alto), this requires manual setup and lacks automated "one-click" client deployment for thousands of seats.

---

**End of Implementation Guide**
