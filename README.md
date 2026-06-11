# Assignment 2 - Application Load Balancer (ALB)

## Objective

Deploy two EC2 instances behind an Application Load Balancer (ALB). The ALB handles all incoming traffic, and EC2 instances are not accessible directly from the internet.

## Architecture Overview

- **VPC:** Custom VPC (`10.0.0.0/16`)
- **Subnets:** Two public subnets (different Availability Zones)
- **Internet Gateway:** Attached for ALB internet access
- **Security Groups:**
  - `ALB-SG`: Allows HTTP from anywhere (0.0.0.0/0)
  - `EC2-SG`: Allows HTTP only from `ALB-SG`
- **EC2 Instances:** Two Amazon Linux 2023 instances, each with a unique web page
- **Target Group:** Health checks on `/`
- **ALB:** Internet-facing, HTTP listener on port 80

## Tasks Completed

| Task | Status |
|------|--------|
| Custom VPC created | ✅ |
| Two public subnets (different AZs) | ✅ |
| Internet Gateway + Route Table | ✅ |
| ALB-SG (HTTP from anywhere) | ✅ |
| EC2-SG (HTTP only from ALB) | ✅ |
| Two EC2 instances with user-data | ✅ |
| Each instance returns different content | ✅ |
| Target Group + Health checks | ✅ |
| ALB created in two public subnets | ✅ |
| ALB DNS name alternates traffic | ✅ |
| EC2 instances not directly accessible | ✅ |

## Screenshots

| Step | Description | Screenshot |
|------|-------------|------------|
| 1 | VPC created | `1-vpc-created.png` |
| 2 | Two subnets created | `2-two-subnets-created.png` |
| 3 | Internet Gateway attached | `3-igw-attached.png` |
| 4 | Route table configured | `4-route-table-configured.png` |
| 5 | Security groups created | `5-security-groups-created.png` |
| 6 | Instance A launched | `6-instance-a-launched.png` |
| 7 | Both instances launched | `7-both-instances-launched.png` |
| 8 | Target group created | `8-target-group-created.png` |
| 9 | ALB created | `9-alb-created.png` |
| 10 | Targets healthy | `10-targets-healthy.png` |
| 11 | ALB test working | `11-alb-test-working.png` |

## Testing Results

- **ALB DNS name:** Returns alternating content from Server A and Server B
- **Direct EC2 access:** Fails (timeout) — security group isolation working
- **Health checks:** Both targets healthy

## Skills Demonstrated

- VPC design and configuration
- Subnet and route table management
- Security group isolation rules
- EC2 user-data scripting
- Application Load Balancer setup
- Target groups and health checks
- AWS Console navigation

## Note

Resources were deleted after completion to avoid ongoing charges. Screenshots document the full process.

