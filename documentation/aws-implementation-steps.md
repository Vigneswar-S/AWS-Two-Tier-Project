# AWS Infrastructure Implementation Steps

## 1. VPC Creation
- Created a custom VPC named `project-vpc`.
- Used the AWS VPC and more wizard.
- Created two public and two private subnets.
- Distributed the subnets across two Availability Zones:
  - eu-north-1a
  - eu-north-1b

## 2. Network Configuration
- Created an Internet Gateway.
- Created one NAT Gateway in a public subnet.
- Allocated and associated an Elastic IP with the NAT Gateway.
- Used the VPC wizard to create public and private route tables.
- Configured subnet associations and network routes through the wizard.

## 3. Bastion Host Configuration
- Launched a public EC2 instance in a public subnet.
- Used the instance as a Bastion Host.
- Connected to private EC2 instances through SSH.

## 4. Launch Template and Auto Scaling
- Created an EC2 Launch Template.
- Created an Auto Scaling Group using the Launch Template.
- Configured the Auto Scaling Group to manage two EC2 instances.
- Distributed the instances across two Availability Zones in private subnets.

## 5. Application Deployment
- Created two HTML web pages using HTML and CSS.
- Connected to each private EC2 instance through the Bastion Host.
- Manually configured the application on both instances.
- Used Python's built-in HTTP server to host the web pages on port 8000.

## 6. Application Load Balancer
- Created an internet-facing Application Load Balancer.
- Configured the ALB across both public subnets.
- Created a target group for the private EC2 instances.
- Configured the ALB listener on HTTP port 80.
- Configured traffic forwarding to the target group on port 8000.
- Used health checks to monitor target availability.

## 7. Project Testing
- Checked the health status of registered EC2 targets.
- Accessed the application using the ALB DNS endpoint.
- Verified that the ALB could distribute requests across the application instances.

## Key Concepts Practiced
- VPC and subnet architecture
- Multi-AZ deployment
- Internet Gateway and NAT Gateway
- Route tables and subnet associations
- Bastion Host and SSH connectivity
- EC2 Launch Templates
- Auto Scaling Groups
- Application Load Balancer
- Target Groups and Health Checks
- Python HTTP Server