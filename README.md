# 🌐 EC2 + NGINX Deployment with Cloudflare DNS

This project documents the full process of deploying an NGINX web server on an AWS EC2 instance and connecting it to a custom domain using Cloudflare DNS.

---

## 🧱 Project Overview

This setup includes:

- An AWS EC2 instance running Linux
- NGINX installed and serving web content
- A custom domain managed through Cloudflare
- Public access via HTTP

---

## ⚙️ Step-by-Step Deployment Guide

---

## Step 1: Buy domain on cloudfare

![Domain Managment](images/Domain.png)

## Step 2: Launch an EC2 Instance

1. Log in to the AWS Management Console.
2. Navigate to **EC2 → Launch Instance**.
3. Choose an **Amazon Machine Image (AMI)**:
   - Recommended: **Ubuntu Server (64-bit)**

> Default SSH user:
>
> - Ubuntu → `ubuntu`
> - Amazon Linux → `ec2-user`

4. Choose an instance type:
   - `t3.micro` (Free Tier eligible)

---

## Step 3: Create a Key Pair

1. Create a new key pair.
2. Download the `.pem` file.
3. Store it securely — this file is required for SSH access.

### Key Pair Configuration

![Key Pair Assigned](images/key_pair_assinged.png)

## Step 4: Configure the Security Group

Add the following **Inbound Rules**:

| Type | Protocol | Port | Source    |
| ---- | -------- | ---- | --------- |
| SSH  | TCP      | 22   | My IP     |
| HTTP | TCP      | 80   | 0.0.0.0/0 |

This allows:

- Secure remote access (SSH)
- Public web access (HTTP)

![Security Groups Inbound](images/security_groups_inbound.png)

---

## Step 5: Connect to the EC2 Instance

Open your terminal and run:

```bash
ssh -i "KeyName.pem" ubuntu@<Public-IP-Address>
```

## Step 6: Install NGINX

### Update the system

```bash
sudo apt update
```

### Install NGINX

```bash
sudo apt install nginx
```

### Start the NGINX service

```bash
sudo systemctl start nginx
```

### Enable NGINX to start on boot

```bash
sudo systemctl status nginx
```

### Check the service status

```bash
sudo systemctl status nginx

```

### Should be shown running like the picture below:

![Running NGINX](images/NGINX_running.png)

## Step 7: Configure Cloudflare DNS

### 1. Get the Public IP Address

From the EC2 instance dashboard, copy the **Public IPv4 address**.

---

### 2. Create a DNS A Record

In **Cloudflare → DNS settings**, create a new record with the following values:

| Field        | Value         |
| ------------ | ------------- |
| Type         | A             |
| Name         | `@` or `www`  |
| IPv4 Address | EC2 Public IP |
| Proxy Status | 🟠 Proxied    |

![DNS Record](images/DNS_record.png)

### 🔎 Cloudflare Proxy Note

When proxying is enabled:

Cloudflare hides the real EC2 IP

`nslookup` will return a Cloudflare IP instead

This improves security and performance

## ✅ Verification

Once DNS propagation completes (usually within a few minutes):

Visit: http://yourdomain.com

You should see the NGINX welcome page.
![Web Page](images/website_page.png)

### 🧪 Troubleshooting Notes

Ensure port 80 is open in the EC2 security group

Verify NGINX is running

Try opening the site in an incognito window

Check Cloudflare settings if HTTPS causes issues

## ✅ Final Result

EC2 instance running successfully

NGINX serving web traffic

Domain correctly connected through Cloudflare

HTTP traffic accessible publicly
