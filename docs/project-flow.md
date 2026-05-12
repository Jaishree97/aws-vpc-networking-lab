# AWS VPC Networking Lab - Project Flow

This document describes the complete workflow followed during the AWS VPC networking lab implementation.

---

# Step 1: Created Custom VPC

A custom VPC was created with the following CIDR block:

```text
192.168.0.0/20
```

Purpose:
- Create isolated AWS network environment
- Host all networking resources securely

---

# Step 2: Created Public and Private Subnets

Two subnets were created inside the VPC.

## Public Subnet

```text
192.168.14.0/26
```

Purpose:
- Host frontend EC2 server
- Allow internet communication

---

## Private Subnet

```text
192.168.14.64/26
```

Purpose:
- Host backend EC2 server
- Allow internal communication only

---

# Step 3: Created Internet Gateway

An Internet Gateway (IGW) was created and attached to the VPC.

Purpose:
- Enable internet access for public subnet resources

---

# Step 4: Configured Route Tables

## Public Route Table

Configured route:

```text
0.0.0.0/0 → Internet Gateway
```

Associated with:
- Public subnet

Purpose:
- Enable outbound internet communication

---

## Private Route Table

Configured only local VPC route.

Associated with:
- Private subnet

Purpose:
- Restrict direct internet access

---

# Step 5: Created Security Groups

Security Group rules configured:

| Protocol | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote Access |
| HTTP | 80 | Web Access |
| ICMP | All | Ping Testing |

Purpose:
- Control inbound and outbound traffic

---

# Step 6: Launched Frontend EC2 Instance

Frontend server launched inside:

```text
public-subnet
```

Configuration:
- Public IP enabled
- SSH access enabled
- Apache installed

Purpose:
- Public-facing server

---

# Step 7: Launched Backend EC2 Instance

Backend server launched inside:

```text
private-subnet
```

Configuration:
- No public IP
- Internal communication only

Purpose:
- Secure backend server

---

# Step 8: Connected EC2 Using PuTTY

Performed:
- PEM to PPK conversion
- SSH authentication
- Remote Linux access

Tools used:
- PuTTY
- PuTTYgen

---

# Step 9: Configured Hostnames

Configured custom hostnames:

## Frontend

```bash
hostnamectl set-hostname frontend
```

## Backend

```bash
hostnamectl set-hostname backend
```

Purpose:
- Easier server identification

---

# Step 10: Validated Internal Connectivity

Connectivity tested using:

```bash
ping <private-ip>
```

Validation:
- Frontend → Backend communication successful
- Backend → Frontend communication successful

---

# Step 11: Installed Apache Web Server

Apache installed using:

```bash
yum install httpd -y
```

Apache service enabled and verified successfully.

Purpose:
- Host simple web application

---

# Step 12: Created Custom Web Page

Custom HTML content added:

```bash
echo "Jaishree Chaure" > /var/www/html/index.html
```

Validation performed using:

```bash
curl localhost
```

---

# Step 13: Performed Linux Networking Validation

Commands used:
- `ip a`
- `ip route`
- `ping`
- `cat /etc/hosts`

Purpose:
- Verify networking configuration
- Validate routing and connectivity

---

# Step 14: Verified Security Configuration

Validated:
- Security Group rules
- ICMP traffic
- SSH communication
- HTTP accessibility

---

# Step 15: Cleaned Up AWS Resources

All AWS resources created during the lab were deleted after testing.

Purpose:
- Avoid unnecessary AWS billing charges

---

# Final Outcome

Successfully implemented:

- Custom AWS VPC
- Public & Private Subnets
- Internet Gateway
- Route Tables
- Security Groups
- Public & Private EC2 Instances
- Internal Communication
- Apache Web Server
- Linux Networking Validation

---

# Key Skills Demonstrated

- AWS Networking
- Linux Administration
- EC2 Management
- Subnetting
- SSH Connectivity
- Apache Configuration
- Network Troubleshooting
- Infrastructure Documentation