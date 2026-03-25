# Linux Security Project

This project shows how to configure a Linux web server and secure it using UFW firewall.

## Features
- Apache web server installation
- Custom web page
- UFW firewall configuration
- Opened only required ports
- Basic Linux networking commands

## Tools Used
- Kali Linux
- Apache2
- UFW

## Server IP
10.0.2.15

## Allowed Ports
- 80 (HTTP)
- 22 (SSH)

## Commands Used

### Install Apache
```bash
sudo apt update
sudo apt install apache2
sudo systemctl start apache2
