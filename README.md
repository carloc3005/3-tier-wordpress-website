# Traditional 3-Tier WordPress Website Deployment on AWS ☁️

![AWS](https://img.shields.io/badge/AWS-VPC%20%7C%20EC2%20%7C%20RDS%20%7C%20ALB-orange?logo=amazon-aws)
![Architecture](https://img.shields.io/badge/Architecture-3--Tier-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> A production-ready 3-Tier Traditional Architecture on AWS for deploying a scalable, reliable, and secure WordPress website.

## 🎯 Overview

This project involves deploying a WordPress website using a 3-Tier Traditional Architecture on AWS. The architecture ensures scalability, reliability, and security for hosting the website. 

**Key Stats:** Highly Available • Secure Private Subnets • ~$1-2 Cost • 3-4 Hours Setup

### ✨ Features

• 🔄 Distributes incoming traffic with an Application Load Balancer (ALB)  
• ⚡ Scalable Compute Layer using Amazon EC2 instances  
• 💾 Managed Database tier using Amazon RDS  
• 🔒 Secure Networking with Public & Private Subnets, Route Tables, and Security Groups  
• 📂 Shared Storage across instances with Amazon EFS  

---

## 🏗️ Architecture

```text
User → Internet Gateway (IGW) → Application Load Balancer (ALB) [Public Subnets]
                                      ↓
                              EC2 Instances (WordPress) [Private App Subnets]
                                      ↓
                               Amazon RDS (MySQL) [Private DB Subnets]
                                      & 
                               Amazon EFS (Shared File Storage)
```

**Services Used:** Amazon VPC • Internet Gateway (IGW) • NAT Gateway • Application Load Balancer (ALB) • Amazon EC2 • Amazon RDS • Amazon EFS • IAM • Route Tables • Security Groups

**Flow:**
1. User requests Website → Traffic routes via IGW to the Application Load Balancer in the Public Subnets.
2. The ALB distributes incoming traffic evenly to EC2 instances located securely in the Private App Tier Subnets.
3. EC2 instances securely fetch configuration and content from the managed Amazon RDS instance in the Private DB Tier Subnets and shared media from Amazon EFS.
4. NAT Gateways in public subnets allow the private EC2 instances to retrieve internet updates without being exposed to the public internet.

---

## 📊 What This Demonstrates

| Category | Description |
|---|---|
| **Architecture** | 3-Tier Architecture, High Availability, Load Balancing, Secure Networking |
| **AWS Networking** | VPC, IGW, NAT Gateways, Public & Private Subnets, Route Tables, Security Groups |
| **AWS Compute** | EC2 Instances, Application Load Balancer (ALB) |
| **AWS Storage & DB**| Amazon RDS (Relational Database), Amazon EFS (Elastic File System) |
| **Security** | IAM Roles, Network Isolation (Private Tiers), Security Group Rules |

---

## 🏗 Infrastructure Details & Setup Steps

Given the detailed configuration required for a 3-Tier architecture, we have broken down the setup into a comprehensive guide. 

👉 **[Read the Full Infrastructure Setup Guide](SETUP_GUIDE.md)** 👈

### High-Level Phases:
1. **Networking Configuration**: VPC, Subnets, Internet & NAT Gateways, and strict Route Tables.
2. **Security & Identity**: Implementing a least-privilege model using 5 chained Security Groups (`ALB` → `Web` → `DB` & `EFS`, plus `SSH`).
3. **Database & Storage**: `CarloEFS` shared file system mapped to `EFSSecurityGroup`, and `Carlo-DB-Project3` private MySQL RDS backend mapped to `DatabaseSecurityGroup`.
4. **Compute & Load Balancing**: Launched Amazon Linux 2023 EC2 instances in private subnets, accessed via Bastion host using PuTTY.
5. **Load Balancing Setup**: Deployed `CarloALB` in the public subnets to distribute incoming HTTP traffic to the private EC2 instances.
6. **Application Setup**: Edited `wp-config.php` to integrate the private RDS endpoints and ran the WordPress install securely via the public ALB DNS endpoint.

---

## 📸 Screenshots

Since this is a deeply involved infrastructure build, I documented the entire step-by-step process as a gallery of unedited AWS Management Console screenshots grouped by architecture tier.

👉 **[View the Full 59-Image Screenshot Documentation here](SCREENSHOTS.md)** 👈

Below is a quick visual summary of the architecture:

### Architectural Diagram
![Architecture Diagram](screenshots/project3-1.png)
*Traditional 3-Tier WordPress deployment architecture on AWS.*

---

## 💼 Portfolio Ready

### Resume Bullet Point
> Architected and deployed a highly available, secure 3-Tier WordPress website on AWS utilizing VPC with isolated public/private subnets, Application Load Balancer, EC2 auto-scaling, Amazon RDS, and Amazon EFS shared storage. 

### Skills Demonstrated
**Cloud Architecture:** 3-Tier Design, High Availability, Load Balancing, Scalability  
**AWS Networking:** VPC, Subnets, NAT Gateways, Internet Gateways, Route Tables, Security Groups  
**AWS Compute & Storage:** EC2, ALB, EFS, RDS (MySQL)  
**Security Operations:** Network isolation, IAM policies, and Security Group fine-tuning.

### Interview Talking Points
**"Walk me through a recent cloud project"**
> "I built a 3-tier traditional architecture on AWS to host a highly available and secure WordPress website. I designed the network with a custom VPC, placing the Application Load Balancer in public subnets while keeping the EC2 web servers and Amazon RDS database completely isolated in private subnets. I used NAT Gateways for secure outbound internet access and EFS for synchronized media storage. This setup ensured both fault tolerance and robust security."

---

## 📊 Project Timeline
- **Estimated Time:** ~4 - 5 hours
- **Estimated Cost:** ~$4 - $6

---

<div align="center">

**Built with ☁️ on AWS**
*2026*
</div>