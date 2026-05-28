# AWS Cloud Web Server Notes

## Objective

Deploy a fully functional web server on AWS EC2 using Ubuntu.

---

## Steps Completed

1. Created AWS account
2. Launched EC2 Ubuntu instance
3. Configured security group (SSH + HTTP)
4. Connected via SSH using .pem key
5. Updated system packages
6. Installed Apache web server
7. Deployed custom HTML website
8. Verified firewall configuration

---

## Issues Encountered

### 1. SSH Connection Timeout

* Cause: Incorrect IP (private IP used)
* Fix: Used public IPv4 address

### 2. Package Installation Error (404)

* Cause: outdated package index
* Fix: `sudo apt update`

---

## Skills Learned

* AWS EC2 deployment
* Linux server management
* SSH authentication
* Web server setup (Apache)
* Firewall configuration
* Cloud troubleshooting
