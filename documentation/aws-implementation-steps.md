
# AWS Infrastructure Implementation Steps

## 1. Create a Custom VPC
- Created a custom Virtual Private Cloud (VPC).
- Configured public and private subnets across two Availability Zones.

## 2. Configure Network Connectivity
- Created an Internet Gateway for internet connectivity.
- Created a NAT Gateway and associated an Elastic IP.
- Configured route tables for public and private subnet traffic.

## 3. Configure Bastion Host
- Launched a Bastion Host EC2 instance in a public subnet.
- Used SSH to securely connect to EC2 instances in private subnets.

## 4. Configure Auto Scaling Group
- Created an Auto Scaling Group to manage EC2 instances.
- Deployed two EC2 instances across two Availability Zones in private subnets.

## 5. Deploy Web Application
- Created two simple HTML web pages.
- Configured the EC2 instances to serve the web application.

## 6. Configure Application Load Balancer
- Created an Application Load Balancer (ALB).
- Configured a target group for the EC2 instances.
- Configured health checks to monitor instance availability.
- Verified traffic distribution through the ALB.

## 7. Project Validation
- Verified target group health.
- Accessed the web application through the ALB DNS endpoint.
- Tested application availability across both EC2 instances.
