# AWS Highly Available Web Application with Auto Scaling and Load Balancing

## Project Overview

Designed and implemented a multi-AZ web application infrastructure on AWS using a custom VPC, public and private subnets, EC2 instances, Auto Scaling Group and Application Load Balancer.

The application is hosted on two private EC2 instances across different Availability Zones. An internet-facing Application Load Balancer distributes incoming traffic between the instances.

## Architecture Diagram

![AWS Architecture](architecture/aws-architecture.png)

## AWS Services Used

- **Amazon VPC:** Created a custom VPC for network isolation.
- **Public and Private Subnets:** Configured four subnets across two Availability Zones.
- **Internet Gateway:** Enabled internet connectivity for public subnet resources.
- **NAT Gateway:** Enabled outbound internet access for private subnet resources.
- **Elastic IP:** Used for the NAT Gateway.
- **Route Tables:** Configured public and private network routing using the VPC creation wizard.
- **Amazon EC2:** Hosted the web application.
- **Bastion Host:** Enabled SSH access to private EC2 instances.
- **Launch Template:** Defined EC2 instance launch configuration.
- **Auto Scaling Group:** Managed two EC2 instances across two Availability Zones.
- **Application Load Balancer:** Distributed incoming HTTP traffic.
- **Target Group:** Registered EC2 instances and monitored their health.

## Application Details

Created two HTML web pages using HTML and CSS and hosted them using Python's built-in HTTP server.

- `index.html` – Page 1 (Blue theme).
- `page2.html` – Page 2 (Pink theme).

**Port Configuration:**
- ALB Listener: HTTP Port 80
- Target Group / Python HTTP Server: Port 8000

## Implementation Highlights

1. Created a custom VPC with two public and two private subnets across two Availability Zones.
2. Configured Internet Gateway, NAT Gateway, Elastic IP and route tables.
3. Launched a public EC2 instance as a Bastion Host.
4. Created an EC2 Launch Template and Auto Scaling Group.
5. Launched two EC2 instances in private subnets across different Availability Zones.
6. Connected to private instances through the Bastion Host using SSH.
7. Manually deployed HTML pages and started Python HTTP servers on both instances.
8. Configured an internet-facing Application Load Balancer using both public subnets.
9. Configured a target group to forward traffic to the application instances on port 8000.
10. Tested application access through the ALB DNS endpoint.

## Prerequisites

- AWS Account
- Basic understanding of AWS networking and EC2
- SSH client (PowerShell or Git Bash)
- EC2 Key Pair
- Basic HTML and Linux command-line knowledge

## Technologies Used

AWS VPC, EC2, NAT Gateway, Internet Gateway, Elastic IP, Route Tables, Launch Template, Auto Scaling Group, Application Load Balancer, Python, HTML, CSS, Git and GitHub.

## Key Learnings

- AWS VPC and subnet configuration.
- Public and private network connectivity.
- Secure access to private EC2 instances through a Bastion Host.
- EC2 Launch Templates and Auto Scaling.
- Multi-AZ application deployment.
- Application Load Balancer and target health checks.
- Basic web application hosting using Python HTTP Server.

## Repository Structure

```text
AWS-Two-Tier-Project/
├── README.md
├── architecture/
│   └── aws-architecture.png
├── application/
│   ├── index.html
│   └── page2.html
└── documentation/
    └── aws-implementation-steps.md
```

## Project Status

Completed – Hands-on AWS infrastructure and web application deployment project.

## Architecture Diagram


## Project Resources

### Architecture Diagram

![AWS Architecture](architecture/aws-architecture.png)

### Application Files

- [First Web Page – index.html](application/index.html)
- [Second Web Page – page2.html](application/page2.html)

### Documentation

- [AWS Implementation Steps](documentation/aws-implementation-steps.md)
