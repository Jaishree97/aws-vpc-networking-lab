# Apache Web Server Setup

This document contains the Apache HTTP Server installation and configuration steps performed on the frontend EC2 instance.

---

# Install Apache HTTP Server

## Command

```bash
yum install httpd -y
```

## Purpose

Installs Apache web server package on the EC2 instance.

---

# Start and Enable Apache Service

## Command

```bash
systemctl enable --now httpd
```

## Purpose

Starts Apache service immediately and enables automatic startup after reboot.

---

# Verify Apache Service Status

## Command

```bash
systemctl status httpd
```

## Purpose

Checks whether Apache web server is running properly.

---

# Create Custom Web Page

## Command

```bash
echo "Jaishree Chaure" > /var/www/html/index.html
```

## Purpose

Creates a simple custom HTML page for testing Apache output.

---

# Verify Apache Output Locally

## Command

```bash
curl localhost
```

## Purpose

Tests the Apache web server from inside the EC2 instance.

---

# Access Web Server from Browser

## Steps

1. Copy Public IP of frontend EC2 instance
2. Paste Public IP into browser
3. Verify Apache page is accessible

---

# Concepts Learned

- Apache installation
- Linux service management
- HTTP web hosting
- Basic web server validation
- Frontend EC2 hosting