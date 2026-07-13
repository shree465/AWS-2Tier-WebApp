# AWS 2-Tier Web Application

## Project Overview

This project demonstrates the deployment of a secure and highly available 2-Tier Web Application on AWS.

The application consists of:

- Custom VPC
- Public and Private Subnets
- EC2 Instance (Web Server)
- RDS MySQL Database
- Application Load Balancer
- Security Groups
- Apache Web Server
- PHP
- MySQL

The EC2 instance is deployed in the Public Subnet behind an Application Load Balancer, while the MySQL database is deployed inside a Private Subnet for better security.

---

# Architecture Diagram

![AWS 2-Tier Architecture](architecture.png)

Example:

![Architecture](architecture.png)

---

# AWS Services Used

- Amazon VPC
- Amazon EC2
- Amazon RDS (MySQL)
- Application Load Balancer
- Security Groups
- Internet Gateway
- Public & Private Subnets

---

# Architecture

Internet

↓

Application Load Balancer

↓

EC2 Web Server (Apache + PHP)

↓

RDS MySQL Database

---

# Project Steps

## Step 1 – Create Custom VPC

Created a custom Virtual Private Cloud with:

- 2 Availability Zones
- 2 Public Subnets
- 2 Private Subnets
- No NAT Gateway
- Internet Gateway

Purpose:

- Isolate the application from other AWS networks.
- Deploy web servers publicly while keeping the database private.

---

## Step 2 – Create Security Groups

Created three Security Groups.

### ALB-SG

Allowed:

- HTTP (80) from Anywhere

Purpose:

Receive incoming user traffic.

---

### Web-SG

Allowed:

- HTTP (80) only from ALB-SG
- SSH (22) from my laptop

Purpose:

Allow only Load Balancer traffic.

---

### RDS-SG

Allowed:

- MySQL (3306) only from Web-SG

Purpose:

Allow database access only from the EC2 instance.

---

## Step 3 – Launch RDS MySQL

Created a MySQL database.

Configuration:

- Engine: MySQL
- Free Tier
- Private Access
- Custom VPC
- RDS Security Group

Purpose:

Store application data securely.

---

## Step 4 – Launch EC2

Created an Ubuntu EC2 instance.

Installed:

- Apache2
- PHP
- PHP MySQL Driver

Connected EC2 with RDS using PHP.

Purpose:

Host the web application.

---

## Step 5 – Configure Application Load Balancer

Created:

- Target Group
- Application Load Balancer

Registered EC2 Instance inside Target Group.

Purpose:

Distribute incoming traffic.

---

# Linux Commands Used

Update Packages

```bash
sudo apt update -y
```

Install Apache & PHP

```bash
sudo apt install apache2 php php-mysql -y
```

Restart Apache

```bash
sudo systemctl restart apache2
```

SSH into EC2

```bash
ssh -i "my-key.pem" ubuntu@<EC2-Public-IP>
```

---

# Security Architecture

Internet

↓

ALB

↓

EC2

↓

RDS

The database is private and accepts traffic only from the EC2 Security Group.

---

# Outcome

Successfully deployed a secure AWS 2-Tier Web Application.

Features:

- Custom VPC
- Public & Private Networking
- Secure Database
- Application Load Balancer
- EC2 + Apache + PHP
- MySQL Connectivity

---

# Skills Demonstrated

- AWS VPC
- EC2
- RDS
- Application Load Balancer
- Security Groups
- Linux
- Apache
- PHP
- MySQL
- Networking
- Cloud Architecture
