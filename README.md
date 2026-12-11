# AWS Infrastructure Provisioning Using Terraform

## Project Overview
This project demonstrates Infrastructure as Code (IaC) using Terraform to provision and manage networking resources on Amazon Web Services (AWS).

The infrastructure configuration includes a Virtual Private Cloud (VPC), public and private subnets, Internet Gateway, route tables, security groups, and EC2 resources.

## Objectives
- Automate AWS infrastructure provisioning using Terraform.
- Understand AWS networking components.
- Organize infrastructure configurations using Terraform files.
- Explore reusable and maintainable infrastructure management.

## Technologies Used
- **Cloud Platform:** AWS
- **Infrastructure as Code:** Terraform
- **Compute:** Amazon EC2
- **Networking:** VPC, Subnets, Internet Gateway, Route Tables
- **Security:** Security Groups
- **Version Control:** Git, GitHub

## Infrastructure Components
- **VPC:** Creates an isolated virtual network in AWS.
- **Public Subnet:** Provides a network segment for resources requiring public connectivity.
- **Private Subnet:** Provides a network segment for resources without direct public exposure.
- **Internet Gateway:** Supports internet connectivity for the VPC.
- **Route Tables:** Define network traffic routing.
- **Security Groups:** Control inbound and outbound traffic.
- **EC2:** Provides virtual compute resources.

## Project Workflow
1. Configure AWS provider settings in Terraform.
2. Define the required infrastructure resources.
3. Configure VPC networking components.
4. Define subnet, routing, and security configurations.
5. Use Terraform commands to initialize, validate, plan, and apply infrastructure configurations.

## Terraform Commands

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

To remove resources created by the configuration:

```bash
terraform destroy
```

**Important:** Run these commands only after reviewing the configuration and confirming the AWS resources and costs involved.

## Key Features
- Infrastructure provisioning through code.
- AWS VPC networking configuration.
- Public and private subnet setup.
- Terraform-based resource management.
- Organized infrastructure configuration files.

## Skills Demonstrated
Terraform, AWS, VPC, EC2, Subnets, Route Tables, Internet Gateway, Security Groups, and Infrastructure as Code.

## Repository
[View Project on GitHub](https://github.com/Ranj4ni/terraform-vpc)

## Author
**Ranjani Raji**

[GitHub Profile](https://github.com/Ranj4ni)
