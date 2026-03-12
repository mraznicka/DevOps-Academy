# Section 1 – Terraform AWS VPC

## What I built

A VPC in AWS with public and private subnets, NAT gateway and internet gateway. I used Terraform modules and variables to organize the code.

## Architecture

```
Internet
    |
Internet Gateway
    |
Public Subnet 1 (eu-west-1a)    Public Subnet 2 (eu-west-1b)
    |
NAT Gateway
    |
Private Subnet 1 (eu-west-1a)   Private Subnet 2 (eu-west-1b)
```

## Resources created

- VPC with CIDR 10.0.0.0/16
- Internet Gateway
- 2 public subnets
- 2 private subnets
- NAT Gateway with Elastic IP
- Route tables for public and private subnets

## Why two subnets in different availability zones?

If one zone goes down the app still works in the other one. This is called high availability.

## Why NAT Gateway?

Private subnets need to access the internet sometimes (for example to download updates) but we don't want anyone from the internet to reach them directly. NAT Gateway allows outbound traffic only.

## How to run

```bash
terraform init
terraform plan
terraform apply
```

## Files

- `main.tf` - main file, calls the vpc module
- `variables.tf` - input variables
- `outputs.tf` - outputs like vpc id and subnet ids
- `modules/vpc/` - all the actual AWS resources
