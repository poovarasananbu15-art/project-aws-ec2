# Deploy a Web Server on AWS EC2 Using Linux

## Project Overview

This project demonstrates how to deploy a Linux-based web server on Amazon EC2 using Amazon Linux 2023 and Apache HTTP Server.

I launched an EC2 instance through the AWS Management Console, configured security group rules, connected to the Linux server, installed Apache, and hosted a static HTML webpage.

## Objectives

- Launch and configure an Amazon EC2 instance.
- Understand basic Linux server administration.
- Configure inbound traffic using Security Groups.
- Install and manage Apache HTTP Server.
- Host a static HTML webpage.
- Access the website using the EC2 public IPv4 address.

## Technologies Used

- AWS EC2
- Amazon Linux 2023
- Apache HTTP Server
- Linux
- HTML
- AWS Security Groups
- SSH / EC2 Instance Connect

## Architecture

User Browser → Internet → EC2 Security Group → Amazon EC2 Instance → Apache Web Server → HTML Website

## Implementation Steps

### 1. Launch EC2 Instance
- Opened the AWS Management Console.
- Selected Amazon EC2.
- Chose Amazon Linux 2023 AMI.
- Selected an eligible instance type.
- Created a key pair.
- Launched the instance.

### 2. Configure Security Group

Configured these inbound rules:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

### 3. Connect to Linux Server

Connected to the EC2 instance using EC2 Instance Connect.

### 4. Install Apache

```bash
sudo dnf update -y
sudo dnf install httpd -y
```

### 5. Start Apache Service

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

### 6. Create Website

Created an HTML file at:

`/var/www/html/index.html`

### 7. Test Website

Tested Apache locally:

```bash
curl http://localhost
```

Opened the website using:

`http://YOUR_PUBLIC_IP`

## Linux Commands Learned

- `whoami`
- `cat /etc/os-release`
- `sudo dnf update -y`
- `sudo dnf install httpd -y`
- `sudo systemctl start httpd`
- `sudo systemctl enable httpd`
- `sudo systemctl status httpd`
- `curl http://localhost`

## Project Results

- Successfully launched an EC2 Linux instance.
- Installed and started Apache HTTP Server.
- Hosted a static HTML webpage.
- Accessed the website using the EC2 public IPv4 address.

## Screenshots

See the `screenshots/` folder for evidence of the EC2 instance, security group configuration, Apache service status, and hosted webpage.

## What I Learned

- EC2 instance creation and configuration.
- Linux server administration.
- Security Group inbound rules.
- Apache installation and service management.
- Hosting a webpage on an AWS EC2 instance.
- Basic web server troubleshooting.

## Author

**POOVARASAN A**

Cloud Computing Fresher | AWS | Linux | Networking | Docker
