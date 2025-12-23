AWS High-Availability & Scalable WordPress Infrastructure
This project demonstrates a professional, 3-tier cloud architecture on AWS. It is designed to be highly available, fault-tolerant, and scalable, moving away from traditional single-server setups to a modern enterprise-grade infrastructure.

🏗 Architecture Overview
The infrastructure is deployed within a custom VPC across multiple Availability Zones (AZs) to ensure no single point of failure.

Networking: * VPC: Custom CIDR block (e.g., 10.0.0.0/16).

Subnets: 2 Public Subnets for the Load Balancer and 4 Private Subnets for Application and Database layers.

Security: Instances are placed in Private Subnets, making them inaccessible directly from the internet.

Compute: Auto Scaling Group (ASG) managing EC2 instances with a Launch Template.

Load Balancing: Application Load Balancer (ALB) distributing traffic across multiple AZs.

Storage: AWS EFS (Elastic File System) used as a shared file system to keep WordPress media and files synchronized across all instances.

Database: Amazon RDS (MySQL) managed service for high performance and automated backups.

🛠 Tech Stack & Features
Infrastructure as Code (Logic): Automated deployment via User Data scripts (Bash).

Scalability: Target Tracking Policy (Scaling based on 50% CPU Utilization).

High Availability: Multi-AZ deployment (us-east-1a, us-east-1b).

Security Groups: Strictly defined Inbound/Outbound rules to allow only necessary traffic (Port 80 for Web, 3306 for DB, 2049 for EFS).

🚀 Troubleshooting: Challenges Faced & Solutions
During the deployment, we encountered and resolved two critical architectural challenges:

1. The "Cannot Select Database" Error
Problem: WordPress was unable to find the schema, although the RDS connection was successful.

Cause: A naming mismatch between the RDS Initial Database Name (wordpressdb) and the name defined in the wp-config.php via User Data.

Solution: Updated the Launch Template with the correct DB name and initiated an Instance Refresh in the ASG to roll out the fix without downtime.

2. Target Group Health Check Failure (HTTP 302)
Problem: The Load Balancer marked instances as "Unhealthy" even though the servers were running.

Cause: WordPress redirects users to the installation wizard (/wp-admin/install.php) on the first run, returning an HTTP 302 redirect code. The ALB was strictly expecting a 200 OK response.

Solution: Adjusted the Target Group's Health Check Success Codes to include 200,302. This allowed the ALB to recognize the redirect as a healthy state during the initial setup phase.

📝 Installation Snippet (User Data)
The following automation script was used in the Launch Template to configure the instances on boot:

#!/bin/bash
# Install Apache, PHP, and MySQL client
yum update -y
yum install -y httpd php php-mysqlnd mariadb105-server
# Mount EFS for shared storage
mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport [EFS-ENDPOINT]:/ /var/www/html
# Download and configure WordPress
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
cp -r wordpress/* /var/www/html/
# (Additional sed commands for wp-config.php automation...)
systemctl start httpd
systemctl enable httpd


📈 Monitoring & Maintenance
CloudWatch: Enabled for monitoring CPU metrics and ASG health.

Instance Refresh: Used to update the fleet whenever the Launch Template version changes.
