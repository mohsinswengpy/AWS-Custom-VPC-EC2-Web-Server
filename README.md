# AWS-Custom-VPC-EC2-Web-Server
Deployed a live Apache Web Server on an Amazon Linux EC2 instance inside a custom-built AWS VPC featuring Public/Private subnet segmentation, Internet Gateway, Route Tables, and Security Group firewall rules

☁️ AWS Custom VPC & EC2 Linux Web Server Deployment




🎯 Project Purpose (Maqsad)

Instead of relying on the default AWS network, production environments require an isolated Custom Virtual Private Cloud (VPC) with strict network segmentation and firewall rules.
In this hands-on AWS Console project, I designed a custom network infrastructure from scratch (10.0.0.0/16), segmented it into Public and Private subnets, configured internet routing, and automated the deployment of an Apache Web Server on an Amazon Linux 2023 EC2 instance using a bootstrap User Data script.

🏗️ Architecture & Network Design


Components Built in AWS (ap-southeast-2 — Sydney):

1. Custom VPC (Mohsin-Cloud-VPC): Isolated virtual network with IPv4 CIDR 10.0.0.0/16.
2. Subnet Segmentation:
	• Public Subnet (10.0.2.0/24): Configured with Auto-assign Public IPv4 enabled to host internet-facing web workloads.
	• Private Subnet (10.0.3.0/24): Isolated internal subnet with no public IP assignment, reserved for backend databases.
3. Internet Gateway (Mohsin-IGW): Attached to Mohsin-Cloud-VPC to enable inbound and outbound internet access.
4. Custom Route Table: Added a default route (0.0.0.0/0 → Mohsin-IGW) and explicitly associated it with Public-Subnet-1.
5. Security Group (Stateful Firewall): Configured inbound rules allowing HTTP (Port 80) from 0.0.0.0/0 for web traffic and SSH (Port 22) for administrative access.
6. EC2 Web Server (Mohsin-Web-Server): Launched a t3.micro Amazon Linux 2023 instance automated via User Data:bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello from Mohsin Khan's AWS Cloud VPC!</h1><p>Deployed on EC2 inside Custom VPC (10.0.1.0/24)</p>" > /var/www/html/index.html
Use code with caution.

🛠️ Real Troubleshooting Issue Faced & Resolved

• Issue (ERR_CONNECTION_TIMED_OUT): After launching the EC2 instance with a Public IPv4 address (3.106.124.236) and opening Port 80 in the Security Group, the webpage timed out in the browser.
• Root Cause & Fix: Inspected the VPC Route Table and identified that only the local VPC route (10.0.0.0/16 -> local) existed without a default internet route. Added 0.0.0.0/0 pointing to Mohsin-IGW (igw-...), which immediately restored end-to-end HTTP connectivity.

✅ Live Deployment Proof

(Note: Following AWS FinOps best practices, the EC2 instance was terminated after verification and screenshot capture to maintain zero idle billing).
