# EC2 Internet Communication in AWS VPC - Networking and Security Configuration

A practical AWS networking project demonstrating how EC2 instances communicate over the internet inside a VPC using Internet Gateway, NAT Gateway, Route Tables, and Security Groups.

## Project Overview

This project covers the complete setup of AWS VPC networking to enable secure internet communication for both public and private EC2 instances. It includes configuring Internet Gateway for public EC2 access, NAT Gateway for private EC2 outbound internet access, and implementing Route Tables, Security Groups, and NACLs for network security and access control.

Project link: https://www.linkedin.com/posts/vinita-baswant_aws-cloudcomputing-networking-activity-7313923893042274305-_Cfd?utm_source=share&utm_medium=member_desktop&rcm=ACoAABpjHZ8B7Eh242YS93_LEpx-FHEw0zNv9ns

## Problem Statement

Configuring EC2 internet access inside a VPC is a common challenge for cloud engineers. Incorrect routing, missing gateway configurations, and overly permissive security groups lead to connectivity failures and security vulnerabilities. This project provides a clear and secure approach to AWS VPC networking.

## Key Features

Public EC2 Internet Access - Internet Gateway enables inbound and outbound internet access
Private EC2 Outbound Access - NAT Gateway allows private instances to access internet securely
Route Table Configuration - Proper routing rules for public and private subnets
Security Groups - Instance-level firewall rules for controlled access
NACLs - Subnet-level network access control lists
Troubleshooting Guide - Common EC2 connectivity issues and fixes

## Technologies Used

AWS VPC - Virtual Private Cloud for network isolation
AWS EC2 - Virtual compute instances in public and private subnets
AWS Internet Gateway - Enables public internet access for VPC
AWS NAT Gateway - Outbound internet access for private EC2 instances
AWS Route Tables - Network traffic routing rules
AWS Security Groups - Instance-level firewall configuration
AWS NACLs - Subnet-level access control lists

## Architecture Diagram

Internet
     |
     |
Internet Gateway (IGW)
     |
     |
VPC (10.0.0.0/16)
     |
     |-- Public Subnet (10.0.1.0/24)
     |        |
     |        |-- EC2 Public Instance
     |        |-- Route: 0.0.0.0/0 via IGW
     |
     |-- Private Subnet (10.0.2.0/24)
              |
              |-- EC2 Private Instance
              |-- Route: 0.0.0.0/0 via NAT Gateway
              |
              NAT Gateway (in public subnet)
                   |
                   |
              Internet Gateway

## How It Works

1. VPC is created with public and private subnets in different availability zones
2. Internet Gateway is attached to the VPC for public internet access
3. Public EC2 instances are placed in the public subnet with a public IP
4. Route Table for public subnet routes 0.0.0.0/0 traffic through Internet Gateway
5. NAT Gateway is placed in the public subnet for private instance outbound access
6. Route Table for private subnet routes 0.0.0.0/0 traffic through NAT Gateway
7. Security Groups restrict inbound traffic to only required ports and trusted IPs

## Results and Impact

Successfully configured secure internet access for both public and private EC2 instances
Implemented least privilege Security Group rules for controlled access
Enabled private EC2 instances to access internet without exposing them publicly
Resolved common EC2 connectivity issues through proper route table configuration
Established a secure and well-architected VPC network for cloud applications

## Setup and Deployment

Prerequisites
AWS Account with appropriate IAM permissions
Basic understanding of IP addressing and CIDR notation

Steps
1. Create a VPC with CIDR block 10.0.0.0/16
2. Create public subnet 10.0.1.0/24 and private subnet 10.0.2.0/24
3. Create and attach Internet Gateway to the VPC
4. Create a public Route Table and add route 0.0.0.0/0 via Internet Gateway
5. Create NAT Gateway in the public subnet with an Elastic IP
6. Create a private Route Table and add route 0.0.0.0/0 via NAT Gateway
7. Launch EC2 instances in respective subnets and configure Security Groups

## Project Structure

aws-vpc-ec2-networking
vpc-setup
  vpc-config.md
  route-tables.md
security
  security-group-rules.md
  nacl-rules.md
screenshots
  vpc-architecture.png
  route-tables.png
  ec2-connectivity.png
README.md

## Author

Vinita Baswant
LinkedIn: https://www.linkedin.com/in/vinita-baswant
GitHub: https://github.com/VinitaBaswant
