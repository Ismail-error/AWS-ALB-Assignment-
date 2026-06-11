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

### 1. VPC Created
![VPC Created](./screenshots/1-vpc-created.png)
*Caption: Custom VPC created with CIDR block 10.0.0.0/16*

### 2. Two Subnets Created
![Two Subnets Created](./screenshots/2-two-subnets-created.png)
*Caption: Public subnets created in eu-west-2a and eu-west-2b*

### 3. Internet Gateway Attached
![IGW Attached](./screenshots/3-igw-attached.png)
*Caption: Internet Gateway created and attached to VPC*

### 4. Route Table Configured
![Route Table](./screenshots/4-route-table-configured.png)
*Caption: Route table with 0.0.0.0/0 route pointing to IGW, both subnets associated*

### 5. Security Groups Created
![Security Groups](./screenshots/5-security-groups-created.png)
*Caption: ALB-SG (HTTP from anywhere) and EC2-SG (HTTP only from ALB-SG)*

### 6. Instance A Launched
![Instance A](./screenshots/6-instance-a-launched.png)
*Caption: Web-Server-A launched in Public-Subnet-AZ1 (eu-west-2a) with user-data script*

### 7. Both Instances Launched
![Both Instances](./screenshots/7-both-instances-launched.png)
*Caption: Web-Server-A and Web-Server-B running in different Availability Zones*

### 8. Target Group Created
![Target Group](./screenshots/8-target-group-created.png)
*Caption: Target group with both instances registered, health check configured on /*

### 9. ALB Created
![ALB Created](./screenshots/9-alb-created.png)
*Caption: Application Load Balancer created in both public subnets with ALB-SG attached*

### 10. Targets Healthy
![Targets Healthy](./screenshots/10-targets-healthy.png)
*Caption: Both instances passing health checks after ALB is active*

### 11. ALB Test Working
![ALB Test](./screenshots/11-alb-test-working.png)
*Caption: Browser showing content from Server A (traffic alternates between instances on refresh)*

## Testing Results

- **ALB DNS name:** Returns alternating content from Server A and Server B
- **Direct EC2 access:** Fails (timeout) — security group isolation working correctly
- **Health checks:** Both targets healthy

## Skills Demonstrated

- VPC design and configuration
- Subnet and route table management
- Security group isolation rules
- EC2 user-data scripting
- Application Load Balancer setup
- Target groups and health checks
- AWS Console navigation
- Git version control
- Markdown documentation

## Note

Resources were deleted after completion to avoid ongoing charges. Screenshots document the full process.

