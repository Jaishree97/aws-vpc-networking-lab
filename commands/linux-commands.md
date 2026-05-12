# Linux Commands Used in AWS VPC Networking Lab

This document contains the basic Linux administration and networking commands used during the AWS VPC networking project.

---

# 1. Switch to Root User

## Command

```bash
sudo su
```

## Purpose

Used to switch from the default EC2 user to the root user for administrative tasks.

---

# 2. Check Current Hostname

## Command

```bash
hostname
```

## Purpose

Displays the current hostname of the Linux server.

---

# 3. Change Hostname

## Frontend Server

```bash
hostnamectl set-hostname frontend
```

## Backend Server

```bash
hostnamectl set-hostname backend
```

## Purpose

Assigns meaningful hostnames to EC2 instances for easier server identification.

---

# 4. Verify IP Address

## Command

```bash
ip a
```

## Purpose

Displays network interface details and assigned private IP addresses.

---

# 5. Check Routing Information

## Command

```bash
ip route
```

## Purpose

Displays routing table information configured inside the Linux server.

---

# 6. Display Network Interface Status

## Command

```bash
nmcli device status
```

## Purpose

Shows active network interfaces and their connection status.

---

# 7. Verify Internet Connectivity

## Command

```bash
ping 8.8.8.8
```

## Purpose

Tests internet connectivity from the EC2 instance.

---

# 8. Check Localhost Connectivity

## Command

```bash
ping 127.0.0.1
```

## Purpose

Verifies loopback interface functionality inside the Linux server.

---

# 9. View Hosts File

## Command

```bash
cat /etc/hosts
```

## Purpose

Displays hostname-to-IP mappings configured locally.

---

# 10. Edit Hosts File

## Command

```bash
vi /etc/hosts
```

## Purpose

Used to add custom hostname mappings inside the Linux server.

---

# 11. Verify Files and Directories

## Command

```bash
ls
```

## Purpose

Lists files and directories in the current location.

---

# 12. View Detailed File Information

## Command

```bash
ls -la
```

## Purpose

Displays detailed file permissions and hidden files.

---

# 13. Create and Edit Files

## Command

```bash
vi backend.pem
```

## Purpose

Used to create and edit files directly inside the Linux server.

---

# 14. Change File Permissions

## Command

```bash
chmod 700 backend.pem
```

## Purpose

Provides secure access permissions to the PEM key file.

---

# 15. SSH into Backend Server

## Command

```bash
ssh -i backend.pem ec2-user@192.168.14.118
```

## Purpose

Establishes secure SSH communication with the backend EC2 instance using private IP.

---

# 16. Exit SSH Session

## Command

```bash
exit
```

## Purpose

Terminates the current SSH session safely.

---

# Key Linux Concepts Learned

- Linux user management
- Hostname configuration
- Network interface validation
- File permissions
- SSH authentication
- Basic Linux networking
- Route verification
- Server administration basics