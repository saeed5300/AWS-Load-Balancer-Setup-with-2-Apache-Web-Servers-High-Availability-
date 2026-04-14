# AWS-Load-Balancer-Setup-with-2-Apache-Web-Servers-High-Availability-

# AWS Load Balancer Setup with 2 Apache Web Servers (High Availability)

##  Overview
This project demonstrates a highly available web architecture on AWS using:
- 2 Apache Web Servers (EC2)
- Application Load Balancer (ALB)
- Target Group with Health Checks

##  Architecture
User → Load Balancer → EC2 Web Servers

## Services Used
- Amazon EC2
- AWS Application Load Balancer
- Security Groups
- Apache Web Server

## ⚙️ Setup Steps

### 1. Launch EC2 Instances
- 2 Ubuntu servers
- Install Apache:
```bash
sudo apt update
sudo apt install apache2 -y
cd /var/www/html/index.html
sudo nano index.html
