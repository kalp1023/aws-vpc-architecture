\# AWS VPC Architecture



\## What I Built

\- 1 VPC (10.0.0.0/16)

\- 2 Public Subnets

\- 2 Private Subnets

\- 1 Internet Gateway

\- 1 Route Table for public subnets

\- 1 Application Load Balancer

\- 1 EC2 Instance (Amazon Linux 2023)

\- 1 RDS MySQL Database

\- 3 Security Groups (alb-sg, ec2-sg, rds-sg)



\## Architecture Diagram



Internet

↓

Internet Gateway

↓

Application Load Balancer

(public-subnet-1, public-subnet-2)

↓

EC2 Instance

(public-subnet-1)

↓

RDS MySQL

(private-subnet-1, private-subnet-2)



\## Security Groups

\- alb-sg  → allows port 80/443 from internet

\- ec2-sg  → allows port 80 from alb-sg only

\- rds-sg  → allows port 3306 from ec2-sg only



\## How to Connect

\- EC2: SSH using key pair

\- RDS: MySQL client from EC2 only

