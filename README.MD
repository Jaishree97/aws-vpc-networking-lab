# AWS VPC Networking Lab with Public & Private EC2 Communication

## 📌 Project Overview

This project demonstrates the implementation of a custom AWS networking infrastructure using Amazon VPC.  
The lab includes:

- Custom VPC creation
- Public and Private subnet configuration
- Internet Gateway setup
- Route Table configuration
- Public & Private EC2 deployment
- Private communication between EC2 instances
- Security Group configuration
- Apache Web Server setup
- Linux networking and troubleshooting

This project helped build a strong understanding of AWS networking fundamentals and real-world cloud infrastructure design.

---

# 🏗️ Architecture

```text
                      AWS Cloud (us-east-2)
                               |
                    +------------------------+
                    |       Custom VPC       |
                    |     192.168.0.0/20     |
                    +------------------------+
                               |
        -------------------------------------------------
        |                                               |
        |                                               |
+----------------------+                  +----------------------+
|    Public Subnet     |                  |    Private Subnet    |
|   192.168.14.0/26    |                  |   192.168.14.64/26   |
|      us-east-2a      |                  |      us-east-2b      |
+----------------------+                  +----------------------+
        |                                               |
        |                                               |
+----------------------+                  +----------------------+
|  Frontend EC2 Server | <--------------> | Backend EC2 Server   |
|    Public Access     |   Private Ping   |   Private Access     |
|    SSH + HTTP        |   Communication  |      Internal Only   |
+----------------------+                  +----------------------+
        |
        |
+----------------------+
|  Internet Gateway    |
|        (IGW)         |
+----------------------+
        |
        |
     Internet
```

---

# 🌍 AWS Region

```bash
us-east-2 (Ohio)
```

---

# 🛠️ AWS Services Used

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

# 🚀 Lab Implementation Steps

## Step 1: Create Custom VPC

Created a custom VPC with the following configuration:

| Configuration | Value |
|---|---|
| VPC Name | my-vpc-01 |
| CIDR Block | 192.168.0.0/20 |
| Tenancy | Default |

### CIDR Information

```text
192.168.0.0/20
```

- Total IPs: 4096
- IP Range:
  ```text
  192.168.0.0 → 192.168.15.255
  ```

---

## Step 2: Create Public & Private Subnets

### Public Subnet

| Configuration | Value |
|---|---|
| Subnet Name | public-subnet |
| Availability Zone | us-east-2a |
| CIDR Block | 192.168.14.0/26 |

### Private Subnet

| Configuration | Value |
|---|---|
| Subnet Name | private-subnet |
| Availability Zone | us-east-2b |
| CIDR Block | 192.168.14.64/26 |

### Subnet Details

| Subnet | Total IPs | Usable IPs |
|---|---|---|
| Public Subnet | 64 | 59 |
| Private Subnet | 64 | 59 |

---

## Step 3: Create and Attach Internet Gateway

Created:

```bash
my-igw
```

Attached Internet Gateway to:

```bash
my-vpc-01
```

Purpose:
- Enables internet communication for resources inside public subnet.

---

## Step 4: Configure Route Tables

### Public Route Table

Created:

```bash
public-route-table
```

Added Route:

| Destination | Target |
|---|---|
| 0.0.0.0/0 | Internet Gateway |

Associated with:
```bash
public-subnet
```

---

### Private Route Table

Created:

```bash
private-route-table
```

Associated with:
```bash
private-subnet
```

No internet route added.

Purpose:
- Keeps backend resources isolated from public internet.

---

## Step 5: Launch Frontend EC2 Instance

| Configuration | Value |
|---|---|
| Instance Name | frontend-server |
| AMI | RedHat |
| VPC | my-vpc-01 |
| Subnet | public-subnet |
| Public IP | Enabled |

### Security Group Rules

Allowed:
- SSH
- HTTP
- ICMP

---

## Step 6: Launch Backend EC2 Instance

| Configuration | Value |
|---|---|
| Instance Name | backend-server |
| AMI | RedHat |
| VPC | my-vpc-01 |
| Subnet | private-subnet |

### Security Group Rules

Allowed:
- SSH
- HTTP
- ICMP

---

## Step 7: SSH Connectivity using PuTTY

Converted:

```bash
.pem → .ppk
```

using:

```bash
PuTTYgen
```

Connected to:
- frontend-server
- backend-server

using SSH authentication.

---

## Step 8: Configure Hostnames

### Frontend Server

```bash
hostnamectl set-hostname frontend
```

### Backend Server

```bash
hostnamectl set-hostname backend
```

---

## Step 9: Test Internal Communication

Performed connectivity testing using:

```bash
ping <private-ip>
```

Enabled:
```bash
ICMP IPv4
```

inside Security Groups for successful communication.

---

## Step 10: Linux Networking Commands

### Check Internet Connectivity

```bash
ping 8.8.8.8
```

### Check IP Address

```bash
ip a
```

### Check Hosts File

```bash
cat /etc/hosts
```

### Edit Hosts File

```bash
vi /etc/hosts
```

Added custom host entries:

```text
127.0.0.34 jaishree
127.0.0.35 vicky
```

---

## Step 11: Install Apache Web Server

### Install Apache

```bash
yum install httpd -y
```

### Enable Apache

```bash
systemctl enable --now httpd
```

### Verify Apache

```bash
systemctl status httpd
```

### Create Custom Web Page

```bash
echo "Jaishree Chaure" > /var/www/html/index.html
```

### Verify Output

```bash
curl localhost
```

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

# 📂 Suggested Repository Structure

```text
aws-vpc-networking-lab/
│
├── README.md
├── screenshots/
│   ├── vpc-creation.png
│   ├── subnet-creation.png
│   ├── route-table.png
│   ├── internet-gateway.png
│   ├── ec2-launch.png
│   └── apache-output.png
│
├── architecture/
│   └── architecture-diagram.png
│
└── commands/
    └── linux-commands.md
```

---

# Screenshots

---

## 1. VPC Created

![VPC Created](screenshots/01-vpc-created.png)

---

## 2. VPC Configuration

![VPC Configuration](screenshots/02-vpc-configuration.png)

---

## 3. Public Subnet Created

![Public Subnet](screenshots/03-public-subnet-created.png)

---

## 4. Private Subnet Created

![Private Subnet](screenshots/04-private-subnet-created.png)

---

## 5. Internet Gateway Attached

![Internet Gateway](screenshots/05-internet-gateway.png)

---

## 6. Public Route Table

![Public Route Table](screenshots/06-public-route-table.png)

---

## 7. Private Route Table

![Private Route Table](screenshots/07-private-route-table.png)

---

## 8. Frontend EC2 Instance

![Frontend EC2](screenshots/08-frontend-ec2.png)

---

## 9. Backend EC2 Instance

![Backend EC2](screenshots/09-backend-ec2.png)

---

## 10. Frontend to Backend Connectivity Test

![Connectivity Test 1](screenshots/10-private-connectivity-test-1.png)

---

## 11. Backend to Frontend Connectivity Test

![Connectivity Test 2](screenshots/11-private-connectivity-test-2.png)

---

## 12. Network Interface Validation

![Network Validation](screenshots/12-network-interface-validation.png)

---

## 13. Frontend Security Group Rules

![Frontend Security Group](screenshots/13-frontend-security-group.png)

---

## 14. Backend Security Group Rules

![Backend Security Group](screenshots/14-backend-security-group.png)
---

# 🎯 Key Learning Outcomes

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

# ✅ Project Outcome

Successfully implemented:

- Custom AWS VPC
- Public & Private Subnets
- Internet Gateway
- Route Tables
- Public EC2 Instance
- Private EC2 Instance
- Private SSH Communication
- Apache Web Server
- Linux Networking

---

# 👩‍💻 Author

**Jaishree Chaure**
