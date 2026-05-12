# Troubleshooting Notes

This document contains issues faced and troubleshooting steps performed during the AWS VPC networking lab.

---

# Issue 1: Ping Not Working Between EC2 Instances

## Problem

Frontend server could not ping backend server.

---

## Root Cause

ICMP traffic was not allowed inside Security Groups.

---

## Solution

Added inbound rule:

| Type | Protocol |
|---|---|
| All ICMP - IPv4 | ICMP |

Result:
- Ping communication successful

---

# Issue 2: SSH Connection Failed

## Problem

Unable to connect to backend EC2 instance using SSH.

---

## Root Cause

Incorrect PEM file permissions.

---

## Solution

Updated permissions using:

```bash
chmod 700 backend.pem
```

Result:
- SSH connection successful

---

# Issue 3: Apache Service Not Accessible

## Problem

Apache web page not loading.

---

## Root Cause

Apache service was not running.

---

## Solution

Started Apache service:

```bash
systemctl enable --now httpd
```

Result:
- Web page accessible successfully

---

# Issue 4: Route Table Misconfiguration

## Problem

Public subnet instances had no internet access.

---

## Root Cause

Internet Gateway route missing from Public Route Table.

---

## Solution

Added route:

```text
0.0.0.0/0 → Internet Gateway
```

Result:
- Internet connectivity restored

---

# Issue 5: PuTTY Authentication Issue

## Problem

PuTTY failed to authenticate using PEM key.

---

## Root Cause

PuTTY requires `.ppk` format instead of `.pem`.

---

## Solution

Converted PEM key using:

```text
PuTTYgen
```

Result:
- Successful SSH login

---

# Key Troubleshooting Skills Learned

- Security Group debugging
- Route Table validation
- SSH troubleshooting
- Apache service debugging
- Linux permission management
- Internal network troubleshooting