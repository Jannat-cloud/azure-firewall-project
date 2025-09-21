<img width="1472" height="586" alt="image" src="https://github.com/user-attachments/assets/6a1cfcc2-aabf-4dc3-a159-402d8c7889b2" /># 🚀 Deploying an Application Behind Azure Firewall

## 📌 Project Overview
This project demonstrates how to securely deploy an Nginx web application **behind an Azure Firewall**, ensuring no direct public access to the VM.  
Key security features:
- **Azure Bastion Host** for secure SSH (no public IPs)
- **Azure Firewall DNAT Rules** to allow controlled external HTTP access
- **Private Subnet Deployment** for the VM

🏗️ Architecture

Azure Firewall: Central entry point for all inbound/outbound traffic.

Azure Bastion: Secure SSH/RDP connectivity without exposing VM public IP.

Private Subnet VM: Ubuntu VM running Nginx, accessible only through Firewall DNAT.

Step 1: Create a Resource Group
Start by creating a resource group named app-fw-project-rg.
This resource group will act as a container for all the resources in this project (VNet, Bastion host, Firewall, and VM).
2. Virtual Network + Subnets
CIDR: 10.0.0.0/16
Automatically creates:
AzureFirewallSubnet
AzureBastionSubnet
Default subnet (for VM)

3. Azure Bastion Host
Enabled during VNet creation
Public IP assigned
Used to SSH into private VM

4. Azure Firewall
SKU: Standard
Firewall Policy defines who can access
Example: allow only your current public IP (not *)

5. Virtual Machine
Name: nginx-web-VM
Region: East US, Zone 1
Admin: SSH Key authentication
Networking: Default subnet, no Public IP
Custom Data (cloud-init script) installs nginx:
"
#!/bin/bash
apt-get update
apt-get install -y nginx
echo "<h1>Hello from Azure Nginx behind Firewall</h1>" > /var/www/html/index.html
systemctl restart nginx
"

6. Firewall Policy (DNAT Rule)

Name: firewall-nginx-rule
Priority: 100
Source IP: Your public IP
Destination: Firewall Public IP
Protocol: TCP
Source Port: Any
Destination Port: 4000
Translated to:
Target: VM Private IP
Port: 80


🔑 Accessing the Application
Browser: http://<FIREWALL_PUBLIC_IP>:4000
Example: http://20.185.184.36:4000
