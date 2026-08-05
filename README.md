# 🖥️ Enterprise Network Services Infrastructure

> Production-grade Linux network services deployment using virtualized infrastructure.

## 📋 Project Overview

Designed and deployed a complete multi-service enterprise network environment using **CentOS 7** and **Ubuntu 20.04** virtual machines. Integrated essential services including DHCP, Zimbra Mail Server, Samba Active Directory Domain Controller, and Apache Web Server into a unified internal network architecture.

**Network Scope:** `192.168.73.0/24`

---

## 🏗️ System Architecture

| VM | Operating System | IP Address | Primary Services |
|:---|:---|:---|:---|
| **CentOS Server** | CentOS 7 | `192.168.73.50` | DHCP · Samba AD DC · DNS |
| **Ubuntu Server** | Ubuntu 20.04 | `192.168.73.20` | Zimbra Mail · Apache Web Server |
| **Ubuntu Client** | Ubuntu 20.04 | DHCP (Dynamic) | Client Access & Verification |

---

## ⚙️ Services Implemented

| Service | Technology | Configuration |
|:---|:---|:---|
| **DHCP Server** | `dhcpd` | Dynamic IP Range: `192.168.73.100-200` |
| **Mail Server** | Zimbra Collaboration Suite | Domain: `mail.it73.local` |
| **Domain Controller** | Samba AD DC | Domain: `it73.local` · OUs: Admins, Staff, Students |
| **Web Server** | Apache HTTPD | Content: `HELLO NMA` · Blue Background |

---

## 🚀 Quick Start Guide

### Prerequisites
- Oracle VM VirtualBox
- CentOS 7 ISO
- Ubuntu 20.04 ISO

### Deployment Steps

```bash
# 1. Verify network connectivity
ping 192.168.73.50
ping 192.168.73.20

# 2. Check DHCP client IP assignment
ip a show eth0

# 3. Access hosted web page
http://192.168.73.20
