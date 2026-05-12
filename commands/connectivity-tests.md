# Connectivity Tests

This document contains the connectivity validation steps performed between EC2 instances inside the AWS VPC.

---

# Verify Private IP Address

## Command

```bash
ip a
```

## Purpose

Displays private IP addresses assigned to EC2 instances.

---

# Frontend to Backend Connectivity Test

## Command

```bash
ping <backend-private-ip>
```

## Example

```bash
ping 192.168.14.118
```

## Purpose

Validates internal communication between frontend and backend EC2 instances using private IP addresses.

---

# Verify Network Routing

## Command

```bash
ip route
```

## Purpose

Displays routing information configured on the Linux server.

---

# Verify Security Group Access

## Validation Performed

Allowed traffic:
- SSH
- HTTP
- ICMP

Purpose:
- Validate communication rules
- Ensure internal VPC traffic works properly

---

# Test Apache Accessibility

## Command

```bash
curl localhost
```

## Purpose

Checks whether Apache service is responding correctly.

---

# Connectivity Validation Results

| Test | Status |
|---|---|
| Frontend → Backend Ping | Successful |
| Apache Service Validation | Successful |
| Public Internet Access | Successful |
| Private Internal Communication | Successful |

---

# Networking Concepts Learned

- Internal VPC communication
- ICMP protocol
- Security Group validation
- Route Table behavior
- Public vs Private networking
- Linux network troubleshooting