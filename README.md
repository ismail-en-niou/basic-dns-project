# 🌐 Basic DNS Setup Project

## 📌 Project Overview

This project demonstrates how to configure basic DNS records for:
- GitHub Pages website hosting
- AWS EC2 static website hosting

It helps understand how domain names connect to web servers using DNS (A records and CNAME).

---

# 🚀 Live Project URLs

## GitHub Pages Website
https://your-github-username.github.io/your-repo-name

## AWS EC2 Website
http://your-ec2-public-ip

---

# 🧱 Task 1: Custom Domain for GitHub Pages

## Step 1: GitHub Pages Setup
- Created a GitHub repository
- Uploaded static HTML website
- Enabled GitHub Pages from repository settings

GitHub Pages URL:
https://your-github-username.github.io/your-repo-name

---

## Step 2: Domain Purchase
Purchased a domain from:
- Namecheap / GoDaddy / Cloudflare

Example domain used:
yourdomain.com

---

## Step 3: DNS Configuration (GitHub Pages)

Added the following DNS records in domain provider:

### A Records:
185.199.108.153  
185.199.109.153  
185.199.110.153  
185.199.111.153  

### CNAME Record:
www → your-github-username.github.io

---

## Step 4: GitHub Custom Domain Setup
- Added custom domain in GitHub Pages settings
- Enabled HTTPS (if available)

---

## Result
GitHub Pages website is accessible at:
https://yourdomain.com

---

# ☁️ Task 2: Custom Domain for AWS EC2

## Step 1: Launch EC2 Instance
- Ubuntu Server AMI
- t2.micro (Free Tier)
- Security Group configured:
  - Port 22 (SSH)
  - Port 80 (HTTP)
- Public IP assigned

---

## Step 2: Install Nginx

```bash
sudo apt update -y
sudo apt install nginx -y
```
Step 3: Deploy Static Website

Created a simple HTML file and placed it in:

/var/www/html/index.html

EC2 Public IP:
http://your-ec2-public-ip

Step 4: Configure DNS for EC2

In domain DNS settings, added:

A Record:

Type: A
Name: @
Value: your-ec2-public-ip

Optional:

Type: A
Name: www
Value: your-ec2-public-ip

Result

EC2 website is accessible at:
http://yourdomain.com

📚 Key Learnings
How DNS works (A records and CNAME)
Mapping domain names to IP addresses
Hosting static websites on GitHub Pages
Deploying websites on AWS EC2
Basic Nginx server configuration
Understanding DNS propagation


https://roadmap.sh/projects/basic-dns
