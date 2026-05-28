# AWS Cloud Architecture

## Overview

This project deploys a simple web server on AWS using an EC2 Ubuntu instance.

---

## Architecture Diagram

```
User Browser
     ↓ HTTP (Port 80)
AWS Security Group Firewall
     ↓
EC2 Ubuntu Server
     ↓
Apache Web Server
     ↓
HTML Website (/var/www/html)
```

---

## Components

* AWS EC2 (Ubuntu Server)
* Apache Web Server
* Security Group (Firewall Rules)
* SSH Access (Port 22)

---

## Network Configuration

* Public IP used for web access
* SSH access restricted via key-based authentication
