VPC and Public Subnets

## Objective
Create a VPC with public subnets and understand CIDR planning.

## VPC Creation
- Created VPC with CIDR 10.0.0.0/16
- Region: ap-south-1

### Steps
1. Open AWS Console → VPC
2. Click Create VPC
3. Enter CIDR and name
4. Create VPC

### Screenshot
![VPC Created](screenshots/vpc-created.png)

---

## Public Subnets
Created two public subnets in different AZs.

| Subnet Name | AZ | CIDR |
|------------|----|------|
| public-subnet-1a | ap-south-1a | 10.0.1.0/24 |
| public-subnet-1b | ap-south-1b | 10.0.2.0/24 |

### Screenshot
![Subnet Created](screenshots/subnet-created.png)

---

## Issue Faced – CIDR Overlap
While creating a subnet, AWS rejected the CIDR due to overlap.

### Root Cause
Subnet CIDR overlapped with VPC CIDR range.

### Fix
Used a smaller /24 CIDR inside the VPC range.

### Learning
Always plan CIDR ranges before subnet creation.
