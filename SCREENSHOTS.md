# 📸 Project Screenshots - Proof of Implementation

**Project:** 3-Tier Traditional Architecture on AWS (WordPress)  
**Completed:** May 2026  
**Status:** ✅ Fully Functional

This document provides visual evidence of the complete, working implementation of a highly available, secure 3-Tier architecture on AWS.

---

## 🎯 Complete Architecture Implementation

### 1. Networking Setup (VPC & Subnets)

The foundation of the project involves creating a custom Virtual Private Cloud and logically grouping subnets across multiple Availability Zones to ensure high availability.

![Step 1](screenshots/project3-1.png)
![Step 2](screenshots/project3-2.png)
![Step 3](screenshots/project3-3.png)
![Step 4](screenshots/project3-4.png)
![Step 5](screenshots/project3-5.png)
![Step 6](screenshots/project3-6.png)
![Step 7](screenshots/project3-7.png)
![Step 8](screenshots/project3-8.png)
![Step 9](screenshots/project3-9.png)
![Step 10](screenshots/project3-10.png)

### 2. Routing, NAT & Internet Gateways

Establishing secure network flows. Public subnets route directly to the Internet Gateway, while Private subnets route to their respective Zonal NAT Gateways for outbound-only internet access.

![Step 11](screenshots/project3-11.png)
![Step 12](screenshots/project3-12.png)
![Step 13](screenshots/project3-13.png)
![Step 14](screenshots/project3-14.png)
![Step 15](screenshots/project3-15.png)
![Step 16](screenshots/project3-16.png)
![Step 17](screenshots/project3-17.png)
![Step 18](screenshots/project3-18.png)
![Step 19](screenshots/project3-19.png)
![Step 20](screenshots/project3-20.png)

### 3. Security Groups (Least Privilege)

Implementation of chained security groups. The ALB accepts public internet traffic, the Web Servers only accept traffic from the ALB, and the Database/EFS exclusively accept traffic from the Web Servers.

![Step 21](screenshots/project3-21.png)
![Step 22](screenshots/project3-22.png)
![Step 23](screenshots/project3-23.png)
![Step 24](screenshots/project3-24.png)
![Step 25](screenshots/project3-25.png)
![Step 26](screenshots/project3-26.png)
![Step 27](screenshots/project3-27.png)
![Step 28](screenshots/project3-28.png)
![Step 29](screenshots/project3-29.png)
![Step 30](screenshots/project3-30.png)

### 4. Storage & Database Setup (EFS & RDS)

Setting up the data layer. `CarloEFS` provides synced media storage across AZs, while Amazon RDS MySQL serves as a highly resilient, private-only backing database for WordPress.

![Step 31](screenshots/project3-31.png)
![Step 32](screenshots/project3-32.png)
![Step 33](screenshots/project3-33.png)
![Step 34](screenshots/project3-34.png)
![Step 35](screenshots/project3-35.png)
![Step 36](screenshots/project3-36.png)
![Step 37](screenshots/project3-37.png)
![Step 38](screenshots/project3-38.png)
![Step 39](screenshots/project3-39.png)
![Step 40](screenshots/project3-40.png)

### 5. Compute Infrastructure (EC2)

Provisioning `MyAppServer1` and `MyAppServer2` using Amazon Linux 2023 OS, `t2.micro` compute, and securing access using robust SSH key pairs directly in internal private subnets.

![Step 41](screenshots/project3-41.png)
![Step 42](screenshots/project3-42.png)
![Step 43](screenshots/project3-43.png)
![Step 44](screenshots/project3-44.png)
![Step 45](screenshots/project3-45.png)
![Step 46](screenshots/project3-46.png)
![Step 47](screenshots/project3-47.png)
![Step 48](screenshots/project3-48.png)
![Step 49](screenshots/project3-49.png)
![Step 50](screenshots/project3-50.png)

### 6. Load Balancing & WordPress Deployment

Connecting the dots. Deploying `CarloALB` over the public tier to route external traffic to the compute instances. Finalizing with WordPress dashboard initialization successfully verified directly through the Load Balancer DNS.

![Step 51](screenshots/project3-51.png)
![Step 52](screenshots/project3-52.png)
![Step 53](screenshots/project3-53.png)
![Step 54](screenshots/project3-54.png)
![Step 55](screenshots/project3-55.png)
![Step 56](screenshots/project3-56.png)
![Step 57](screenshots/project3-57.png)
![Step 58](screenshots/project3-58.png)
![Step 59](screenshots/project3-59.png)

---

## 🏆 Technical Achievements Demonstrated

### 1. High Availability Design
• ✅ Application deployed simultaneously across two AZs (`us-west-2a` and `us-west-2b`).
• ✅ Amazon RDS backing store provisioned reliably.
• ✅ Application Load Balancer distributes requests dynamically.

### 2. Deep Defense Networking
• ✅ Strict routing decoupled public and internal subnets.
• ✅ NAT Gateways utilized strictly for necessary software updates blocking inbound queries.
• ✅ Complete implementation of least privilege principle via cascading Security Groups.

### 3. State/Data Consistency
• ✅ Mounted Elastic File System ensures images uploaded by one Web server are accessible immediately by all others.
• ✅ Synchronized Database acts as a central source of truth mapping natively to private internal IP addresses without spanning the internet.