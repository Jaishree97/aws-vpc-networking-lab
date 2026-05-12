# AWS VPC Networking Lab with Public & Private EC2 Communication

![AWS](https://img.shields.io/badge/AWS-VPC-orange)
![EC2](https://img.shields.io/badge/AWS-EC2-yellow)
![Linux](https://img.shields.io/badge/Linux-RedHat-blue)
![Networking](https://img.shields.io/badge/Domain-Networking-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)
---

# 📌 Project Overview

This project demonstrates the implementation of a custom AWS networking infrastructure using Amazon VPC.

The lab includes:

- Custom VPC creation
- Public & Private subnet configuration
- Internet Gateway setup
- Route Table configuration
- Public & Private EC2 deployment
- Security Group configuration
- Internal EC2 communication
- Apache Web Server setup
- Linux networking validation

This project helped build practical understanding of AWS networking fundamentals and secure cloud infrastructure design.

---

# 🎯 Project Objective

The objective of this project is to design and implement a secure AWS VPC architecture with:

- Public and private subnets
- Secure EC2 communication
- Internet Gateway configuration
- Route Tables
- Security Groups
- Internal connectivity validation
- Linux server management

---

# 🏗️ Architecture Diagram

```text
AWS Cloud (us-east-2)
│
├── Custom VPC (192.168.0.0/20)
│
├── Public Subnet (192.168.14.0/26)
│   ├── Frontend EC2
│   ├── Public IP Enabled
│   ├── SSH Access
│   └── Apache Web Server
│
├── Private Subnet (192.168.14.64/26)
│   ├── Backend EC2
│   └── Internal Communication Only
│
├── Internet Gateway
│
└── Route Tables
    ├── Public Route → Internet Gateway
    └── Private Route → Internal Only
```

---

# 📂 Repository Structure

```text
aws-vpc-networking-lab/
│
├── README.md
│
├── screenshots/
│   ├── 01-vpc-created.png
│   ├── 02-vpc-configuration.png
│   ├── 03-public-subnet-created.png
│   ├── 04-private-subnet-created.png
│   ├── 05-internet-gateway.png
│   ├── 06-public-route-table.png
│   ├── 07-private-route-table.png
│   ├── 08-frontend-ec2.png
│   ├── 09-backend-ec2.png
│   └── 10-private-connectivity-test.png
│
├── commands/
│   ├── linux-commands.md
│   ├── apache-setup.md
│   └── connectivity-tests.md
│
├── notes/
│   ├── subnetting-notes.md
│   ├── vpc-concepts.md
│   └── troubleshooting.md
│
└── docs/
    └── project-flow.md
```

---

# 🌍 AWS Region

```text
us-east-2 (Ohio)
```

---

# 🧰 AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Create isolated network |
| EC2 | Launch virtual servers |
| Internet Gateway | Internet access |
| Route Tables | Network routing |
| Security Groups | Traffic filtering |
| Apache HTTP Server | Web hosting |
| PuTTY | SSH connectivity |

---

# ✅ Prerequisites

- AWS Account
- EC2 Key Pair
- PuTTY & PuTTYgen
- Basic Linux Knowledge
- Understanding of CIDR & Subnetting

---

# 🚀 Lab Implementation Steps

## Step 1: Create Custom VPC

Created custom VPC with CIDR block:

```text
192.168.0.0/20
```

Purpose:
- Create isolated AWS network environment
- Host networking resources securely

---

## Step 2: Create Public & Private Subnets

### Public Subnet

| Configuration | Value |
|---|---|
| Subnet Name | public-subnet |
| CIDR Block | 192.168.14.0/26 |
| Availability Zone | us-east-2a |

### Private Subnet

| Configuration | Value |
|---|---|
| Subnet Name | private-subnet |
| CIDR Block | 192.168.14.64/26 |
| Availability Zone | us-east-2b |

---

## Step 3: Configure Internet Gateway

Created and attached Internet Gateway to VPC.

Purpose:
- Enable internet access for public subnet resources

---

## Step 4: Configure Route Tables

### Public Route Table

Configured route:

```text
0.0.0.0/0 → Internet Gateway
```

Associated with:
- Public subnet

---

### Private Route Table

Configured local routing only.

Associated with:
- Private subnet

---

## Step 5: Launch Frontend EC2 Instance

| Configuration | Value |
|---|---|
| Instance Name | frontend-server |
| AMI | RedHat |
| Subnet | public-subnet |
| Public IP | Enabled |

---

## Step 6: Launch Backend EC2 Instance

| Configuration | Value |
|---|---|
| Instance Name | backend-server |
| AMI | RedHat |
| Subnet | private-subnet |

---

## Step 7: Configure Security Groups

Configured inbound rules:

| Protocol | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote Access |
| HTTP | 80 | Web Access |
| ICMP | All | Connectivity Testing |

---

## Step 8: Validate Internal Connectivity

Connectivity tested successfully between frontend and backend EC2 instances using private IP addresses.

---

## Step 9: Install Apache Web Server

Apache installed and configured successfully on frontend EC2 instance.

Validation performed using:

```bash
curl localhost
```

---

# 🐧 Linux Commands Documentation

Detailed Linux command documentation available here:

- [Linux Commands](commands/linux-commands.md)
- [Apache Setup](commands/apache-setup.md)
- [Connectivity Tests](commands/connectivity-tests.md)

---

# 📝 Additional Notes

Detailed conceptual and troubleshooting notes available here:

- [Subnetting Notes](notes/subnetting-notes.md)
- [VPC Concepts](notes/vpc-concepts.md)
- [Troubleshooting Notes](notes/troubleshooting.md)

---

# 📄 Project Workflow Documentation

Complete project implementation workflow available here:

- [Project Flow](docs/project-flow.md)

---

# 📸 Screenshots

## VPC Created

![VPC Created](screenshots/01-vpc-created.png)

---

## Private Connectivity Validation

![Connectivity Test](screenshots/10-private-connectivity-test.png)

---

# 🔐 Security Concepts Learned

- Public vs Private Subnets
- Internet Gateway
- Route Tables
- Security Groups
- ICMP Protocol
- SSH Communication
- Internal VPC Communication

---

# ⚠️ Challenges Faced

- ICMP traffic blocked by Security Groups
- Route Table association issues
- SSH authentication troubleshooting
- Apache service validation
- Internal connectivity debugging

---

# 🧠 Key Learning Outcomes

After completing this project, I learned:

- AWS VPC networking fundamentals
- CIDR calculations and subnetting
- Public vs Private architecture
- Route Table configuration
- Internet Gateway setup
- EC2 deployment
- Security Group configuration
- Linux networking basics
- Apache web server setup
- Internal server communication

---

# 🧹 Cleanup

All AWS resources created during this lab were deleted after testing to avoid unnecessary AWS billing charges.

---

# 🚀 Future Improvements

- Add NAT Gateway
- Implement Bastion Host
- Configure NACLs
- Automate infrastructure using Terraform
- Add CloudWatch monitoring
- Configure Load Balancer

---

# 👩‍💻 Author

**Jaishree Chaure**

Passionate about AWS, Linux, Networking, and DevOps Engineering.  
Currently building hands-on cloud and infrastructure projects to strengthen practical skills in AWS and DevOps.

🔗 GitHub: https://github.com/Jaishree97