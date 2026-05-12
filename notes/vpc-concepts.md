# AWS VPC Concepts

This document contains important AWS VPC networking concepts learned during the lab.

---

# What is VPC?

VPC (Virtual Private Cloud) is a logically isolated virtual network inside AWS where cloud resources can be launched securely.

---

# Components Used in This Lab

- VPC
- Subnets
- Internet Gateway
- Route Tables
- Security Groups
- EC2 Instances

---

# Internet Gateway (IGW)

Internet Gateway allows communication between the VPC and the internet.

### Purpose

- Enables public internet access
- Used by public subnet resources

---

# Route Table

Route Table controls network traffic routing inside the VPC.

---

# Public Route Table

Contains:

```text
0.0.0.0/0 → Internet Gateway
```

Purpose:
- Enables internet access

---

# Private Route Table

Contains:

```text
local route only
```

Purpose:
- Internal communication inside VPC

---

# Security Groups

Security Groups act as virtual firewalls for EC2 instances.

---

# Rules Configured

| Protocol | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote Access |
| HTTP | 80 | Web Access |
| ICMP | All | Ping Connectivity |

---

# Public Subnet

Characteristics:
- Internet accessible
- Public IP enabled
- Frontend EC2 hosted

---

# Private Subnet

Characteristics:
- No direct internet access
- Backend communication only
- Internal resources hosted

---

# EC2 Instances

## Frontend Server

- Public subnet
- SSH access enabled
- Apache server installed

## Backend Server

- Private subnet
- Internal communication only

---

# Internal Communication

Communication between frontend and backend servers was tested using private IP addresses.

---

# Key Networking Concepts Learned

- AWS VPC architecture
- Public vs private networking
- Internet Gateway usage
- Route Table behavior
- Security Group filtering
- Internal VPC communication