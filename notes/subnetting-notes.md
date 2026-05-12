# Subnetting Notes

This document contains subnetting concepts learned during the AWS VPC networking lab.

---

# What is CIDR?

CIDR (Classless Inter-Domain Routing) is a method used to allocate IP addresses and divide networks into smaller subnets.

Example:

```text
192.168.0.0/20
```

- `192.168.0.0` → Network Address
- `/20` → Subnet Mask

---

# CIDR Formula

Formula used to calculate total IP addresses:

```text
2^(32 - subnet-mask)
```

Example:

```text
2^(32-20) = 4096 IPs
```

---

# VPC CIDR Used

```text
192.168.0.0/20
```

### Range

```text
192.168.0.0 → 192.168.15.255
```

### Total IPs

```text
4096
```

---

# Public Subnet Used

```text
192.168.14.0/26
```

### Calculation

```text
2^(32-26) = 64 IPs
```

### Usable IPs

AWS reserves 5 IPs.

```text
64 - 5 = 59 usable IPs
```

### Range

| Item | Value |
|---|---|
| Network Address | 192.168.14.0 |
| First IP | 192.168.14.1 |
| Last IP | 192.168.14.62 |
| Broadcast Address | 192.168.14.63 |

---

# Private Subnet Used

```text
192.168.14.64/26
```

### Range

| Item | Value |
|---|---|
| Network Address | 192.168.14.64 |
| First IP | 192.168.14.65 |
| Last IP | 192.168.14.126 |
| Broadcast Address | 192.168.14.127 |

---

# Public vs Private Subnet

| Public Subnet | Private Subnet |
|---|---|
| Has Internet Access | No Direct Internet Access |
| Uses Internet Gateway | Internal Communication Only |
| Public EC2 Hosted | Backend EC2 Hosted |

---

# Key Concepts Learned

- CIDR notation
- Subnetting
- Network ranges
- Public vs private architecture
- AWS reserved IP addresses
- IP allocation planning