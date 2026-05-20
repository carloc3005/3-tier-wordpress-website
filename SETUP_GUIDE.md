# Infrastructure Setup Guide 🛠️

This guide provides a detailed, step-by-step breakdown of the AWS infrastructure configuration for the 3-Tier WordPress Architecture.

## Step 1: Networking Setup - VPC and Subnets
- **VPC (`MyVPC`)**: Custom VPC with CIDR `10.0.0.0/16`
- **Internet Gateway (`MyIGW`)**: Attached to the VPC to enable internet access for public subnets.
- **6 Subnets** spread across 2 Availability Zones (`us-west-2a` and `us-west-2b`):
  - **Public Subnets**: `carlo-PublicSubnet1` (10.0.0.0/24) and `carlo-PublicSubnet2` (10.0.1.0/24)
  - **Private App Subnets**: `carlo-PrivateSubnet1` (10.0.2.0/24) and `carlo-PrivateSubnet2` (10.0.3.0/24)
  - **Private DB Subnets**: `carlo-PrivateDBSubnet1` (10.0.4.0/24) and `carlo-PrivateDBSubnet2` (10.0.5.0/24)

## Step 2: Routing & NAT Gateways
- **Elastic IPs**: Allocated 2 Public Elastic IPs for the dual NAT Gateways.
- **NAT Gateways**:
  - **`NATGateway1`**: Deployed in `carlo-PublicSubnet1` (AZ1) to provide outbound internet access for private resources.
  - **`NATGateway2`**: Deployed in `carlo-PublicSubnet2` (AZ2) to provide outbound internet access for private resources in the second AZ.
- **Route Tables**: 
  - **`PublicRouteTable`**: Associated with the Public Subnets. Contains a route (`0.0.0.0/0`) pointing to the Internet Gateway (`MyIGW`).
  - **`PrivateRouteTableAZ1`**: Associated with `carlo-PrivateSubnet1` and `carlo-PrivateDBSubnet1`. Contains a route (`0.0.0.0/0`) pointing to `NATGateway1`.
  - **`PrivateRouteTableAZ2`**: Associated with `carlo-PrivateSubnet2` and `carlo-PrivateDBSubnet2`. Contains a route (`0.0.0.0/0`) pointing to `NATGateway2`.

## Step 3: Security Groups Setup (Least Privilege)
We implemented a strict security model using chained Security Groups to control traffic between the tiers:

1. **`ALBSecurityGroup`** (Public Tier)
   - **Inbound**: Allows HTTP (80) and HTTPS (443) from anywhere (`0.0.0.0/0`).
   - **Outbound**: Allows all traffic.
   - **Purpose**: Exposes the Application Load Balancer to the public internet.

2. **`WebServerSecurityGroup`** (App Tier)
   - **Inbound**: Allows HTTP (80) and HTTPS (443) *only* from the `ALBSecurityGroup`. 
   - **Outbound**: Allows all traffic (`0.0.0.0/0`).
   - **Purpose**: Ensures EC2 instances only receive traffic passing through the Load Balancer.

3. **`DatabaseSecurityGroup`** (Data Tier)
   - **Inbound**: Allows MySQL/Aurora (3306) *only* from the `WebServerSecurityGroup`.
   - **Outbound**: Allows all traffic.
   - **Purpose**: Secures the RDS database so only the internal web servers can query it.

4. **`EFSSecurityGroup`** (Storage Tier)
   - **Inbound**: Allows NFS (2049) *only* from the `WebServerSecurityGroup` (and other internal SGs).
   - **Outbound**: Allows all traffic.
   - **Purpose**: Secures the shared Elastic File System used for WordPress media files.

5. **`SSHSecurityGroup`** (Management)
   - **Inbound**: Allows SSH (22) from your specific IP Address and internal VPC sources.
   - **Outbound**: Allows all traffic.
   - **Purpose**: Secure remote access for administration.

## Step 4: Storage Setup - Amazon EFS
To ensure that any media uploaded to WordPress is available across all EC2 instances, we configured a shared Elastic File System (EFS).
- **File System Name**: `CarloEFS`
- **VPC Integration**: Attached strictly to `MyVPC`.
- **Settings**: Elastic throughput, Transition into Infrequent Access (30 days), Automatic backups enabled, and Encryption enabled.
- **Network Access**: Configured Mount Targets in both `us-west-2a` and `us-west-2b` Availability Zones using the `EFSSecurityGroup`.

## Step 5: Database Setup - Amazon RDS (MySQL)
Configured a managed MySQL instance for the WordPress database backend.
- **Subnet Group**: Created `MyDBSubnetGroup` linking to our VPC (`MyVPC`) and selecting the two database subnets (`carlo-PrivateDBSubnet1` and `carlo-PrivateDBSubnet2`).
- **Engine**: MySQL (Free tier template, Single-AZ deployment).
- **Instance Details**: 
  - **Identifier**: `Carlo-DB-Project3`
  - **Master Username**: `admin`
  - **Authentication**: Password authentication (Self-managed).
- **Connectivity**:
  - Attached to `MyVPC` via `mydbsubnetgroup`.
  - **Public Access**: Disabled (`No`). The database is entirely private.
  - **Security Group**: Selected our pre-configured `DatabaseSecurityGroup` to restrict access strictly to the Web Tier.

## Step 6: Compute Setup - EC2 Instances
We provisioned two EC2 instances to serve as our Web Tier.
- **AMIs**: Selected the Amazon Linux 2023 AMI (kernel-6.1, x86_64, Free tier eligible).
- **Instance Type**: `t2.micro`
- **Instances**:
  - **`MyAppServer1`**: Deployed in `carlo-PrivateSubnet1` (AZ1).
  - **`MyAppServer2`**: Deployed in `carlo-PrivateSubnet2` (AZ2).
- **Authentication**: Created a new RSA Key Pair named `MyKeyPair`. Transformed and utilized the private key in `.ppk` format for SSH authentication.
- **Networking**: Assigned the `WebServerSecurityGroup` to both instances to restrict inbound access strictly to our Load Balancer and internal VPC sources.
- **Storage**: Configured with an 8 GiB gp3 root EBS volume for rapid booting and local operations.

## Step 7: Load Balancing - Application Load Balancer
To distribute traffic evenly across our instances and provide a single entry point for our users, we stood up an Application Load Balancer (ALB).
- **Name**: `CarloALB`
- **Scheme**: Internet-facing (IPv4).
- **Network Mapping**: Attached to `MyVPC` and mapped to the two Public Subnets (`carlo-PublicSubnet1` in `us-west-2a` and `carlo-PublicSubnet2` in `us-west-2b`).
- **Security**: Bound to the `ALBSecurityGroup` (allowing public HTTP/HTTPS).
- **Routing**: Configured an HTTP:80 Listener that forwards all incoming traffic to a Target Group (`MyAppServers`), which registers our two private EC2 instances.

## Step 8: Application Configuration (WordPress via ALB)
Once the ALB was fully provisioned and the instances registered successfully as healthy targets, we performed the WordPress installation through the Load Balancer DNS.
1. **Database Configuration**: 
   - We modified the `wp-config.php` file on the instances via SSH.
   - Connected `wordpress` DB via the private RDS endpoint.
2. **Installation Wizard**: Accessed the WordPress frontend *using the ALB DNS URL* (`http://carloalb-...elb.amazonaws.com`) to complete the "famous five-minute install".
   - **Site Title**: `My AWS 3-Tier Blog`
   - Verified that the `WordPress Address` and `Site Address` URLs in General Settings correctly matched the high-availability Load Balancer domain.

**Deployment Complete!** The highly available, secure WordPress site is fully operational across two Availability Zones on AWS.