# AWS Highly Available Web Application with Load Balancing

## Project Overview
Designed and deployed a highly available web application infrastructure using AWS services. The project demonstrates network isolation, secure access to private EC2 instances, automatic scaling, and traffic distribution using an Application Load Balancer.

## AWS Services Used
- **Amazon VPC:** Created a custom virtual private cloud.
- **Public and Private Subnets:** Separated public-facing and application resources.
- **Amazon EC2:** Hosted the web application on two EC2 instances.
- **NAT Gateway:** Enabled outbound internet connectivity for private instances.
- **Elastic IP:** Provided a static public IP for the relevant public-facing resource.
- **Bastion Host:** Enabled SSH access to private EC2 instances.
- **Auto Scaling Group:** Managed application EC2 instances.
- **Application Load Balancer:** Distributed incoming traffic across application instances.

## Architecture and Implementation

1. Created a custom VPC with public and private subnets.
2. Configured Internet Gateway, NAT Gateway, Elastic IP, and route tables for network connectivity.
3. Launched a Bastion Host in the public subnet to access private EC2 instances through SSH.
4. Configured an Auto Scaling Group with two EC2 application instances in private subnets.
5. Deployed simple web pages on the application instances.
6. Configured an Application Load Balancer to distribute incoming traffic across the EC2 instances.
7. Verified application accessibility through the Load Balancer.

## Key Learnings
- AWS VPC networking and subnet configuration.
- Public and private network architecture.
- SSH connectivity through a Bastion Host.
- NAT Gateway and route table configuration.
- EC2 Auto Scaling fundamentals.
- Application Load Balancer and traffic distribution.
- Deploying and testing a basic web application on EC2.

## Project Status
Completed – Hands-on AWS implementation.

## Architecture Diagram

![AWS Architecture](architecture/aws-architecture.png)


## Application Details

The project includes two simple HTML web pages hosted on separate Amazon EC2 instances.

- **index.html:** Displays the first web page with a blue theme (Server 1).
- **page2.html:** Displays the second web page with a pink theme (Server 2).

Both pages demonstrate how an Application Load Balancer distributes incoming traffic across multiple EC2 instances managed by an Auto Scaling Group.

## Application Structure

```text
application/
├── index.html
└── page2.html
```

## Prerequisites

- AWS Account
- Basic understanding of AWS networking and EC2
- SSH client (PowerShell or Git Bash)
- EC2 Key Pair (.pem file)
- Basic HTML knowledge

## Technologies Used

- Amazon VPC
- Amazon EC2
- Internet Gateway
- NAT Gateway
- Elastic IP
- Bastion Host
- Auto Scaling Group
- Application Load Balancer
- HTML and CSS
- Git and GitHub
