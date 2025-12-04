# Web Application Deployment on AWS with Terraform

This Terraform configuration deploys a secure web application infrastructure on AWS including VPC, EC2, RDS PostgreSQL, and S3.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     AWS Infrastructure                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐      ┌─────────────────┐             │
│  │  Public Subnet  │      │  Private Subnet │             │
│  │  (us-east-1a)   │      │   (us-east-1a)  │             │
│  │                 │      │                 │             │
│  │  ┌───────────┐  │      │                 │             │
│  │  │   EC2     │  │      │                 │             │
│  │  │ Instance  │◄─┼──────┤                 │             │
│  │  │ (Web App) │  │      │                 │             │
│  │  └───────────┘  │      │                 │             │
│  │       │         │      │                 │             │
│  │       ▼         │      │                 │             │
│  │  ┌───────────┐  │      │                 │             │
│  │  │   Nginx   │  │      │                 │             │
│  │  │   Proxy   │  │      │                 │             │
│  │  └───────────┘  │      │                 │             │
│  └─────────┬───────┘      └─────────────────┘             │
│            │                                               │
│  ┌─────────▼───────┐      ┌─────────────────┐             │
│  │  Public Subnet  │      │  Private Subnet │             │
│  │  (us-east-1b)   │      │   (us-east-1b)  │             │
│  │                 │      │                 │             │
│  │                 │      │                 │             │
│  │                 │      │                 │             │
│  │                 │      │                 │             │
│  └─────────────────┘      └────────┬────────┘             │
│                                     │                      │
│  ┌──────────────────────────────────▼──────────────────┐  │
│  │               Database Subnet (us-east-1a)          │  │
│  │                                                    │  │
│  │                 ┌──────────────┐                   │  │
│  │                 │   RDS        │                   │  │
│  │                 │ PostgreSQL   │                   │  │
│  │                 └──────────────┘                   │  │
│  └────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                      S3 Bucket                      │  │
│  │                 (Static Assets)                     │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Features

- **Secure VPC Architecture** with public and private subnets
- **EC2 Instance** running your Dockerized web application
- **RDS PostgreSQL** database with secure configuration
- **S3 Bucket** for static assets with encryption and versioning
- **Security Groups** with least-privilege access
- **IAM Roles** with appropriate permissions
- **CloudWatch Logging** for monitoring
- **Nginx Reverse Proxy** for EC2 instances
- **Free Tier Compliant** configuration

## Prerequisites

1. **AWS Account** with Free Tier eligibility (or appropriate budget)
2. **Terraform** installed (version >= 1.0)
3. **AWS CLI** configured with credentials
4. **Docker Image** of your web application (stored in Docker Hub, ECR, or other registry)

## File Structure

```
terraform-webapp/
├── main.tf              # Main Terraform configuration
├── variables.tf         # Variable definitions
├── outputs.tf          # Output values
├── terraform.tfvars    # Variable values (create from template)
├── userdata.sh         # EC2 initialization script
├── README.md           # This file
└── .gitignore          # Git ignore file
```

## Configuration

### 1. Clone and Initialize

```bash
# Clone your repository
git clone <your-repo-url>
cd terraform-webapp

# Initialize Terraform
terraform init
```

### 2. Configure Variables

Copy the example variables file and update with your values:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` with your configuration:

```hcl
# Basic Configuration
aws_region = "us-east-1"
project_name = "my-webapp"
environment = "development"

# Network Configuration
vpc_cidr = "10.0.0.0/16"
availability_zones = ["us-east-1a", "us-east-1b"]
public_subnet_cidrs = ["10.0.1.0/24", "10.0.2.0/24"]
private_subnet_cidrs = ["10.0.3.0/24", "10.0.4.0/24"]
database_subnet_cidrs = ["10.0.5.0/24", "10.0.6.0/24"]

# EC2 Configuration
ec2_instance_type = "t2.micro"  # Free Tier eligible
ec2_volume_size = 8
app_port = 3000
ssh_ip = "YOUR_IP_ADDRESS/32"  # Replace with your IP

# Database Configuration
db_engine_version = "15"  # Let AWS choose latest 15.x
db_instance_class = "db.t3.micro"
db_allocated_storage = 20
db_name = "webappdb"
db_username = "admin"
db_password = "YourSecurePassword123!"  # Change this!
db_multi_az = false
db_backup_retention = 1
db_deletion_protection = false

# Docker Configuration (Update with your image)
docker_image = "your-username/your-app:latest"
```

### 3. Update User Data Script

Edit `userdata.sh` and replace `your-docker-image:latest` with your actual Docker image name:

```bash
# Line in userdata.sh to update:
docker run -d \
  --name webapp \
  --restart always \
  -p 3000:3000 \
  -e DB_HOST=${db_endpoint} \
  # ... other environment variables
  your-docker-image:latest  # ← Change this to your image
```

If using a private registry, add authentication in `userdata.sh`:

```bash
# For Docker Hub:
docker login -u YOUR_USERNAME -p YOUR_PASSWORD

# For AWS ECR:
aws ecr get-login-password --region ${region} | \
  docker login --username AWS --password-stdin YOUR_ACCOUNT_ID.dkr.ecr.${region}.amazonaws.com
```

### 4. Deploy Infrastructure

```bash
# Review the plan
terraform plan

# Apply the configuration
terraform apply -auto-approve
```

## Outputs

After successful deployment, Terraform will output:

- **EC2 Public DNS**: URL to access your application
- **RDS Endpoint**: Database connection endpoint
- **S3 Bucket Name**: Name of the created S3 bucket
- **VPC ID**: ID of the created VPC
- **Security Group IDs**: IDs of the security groups

## Accessing Your Application

1. **Web Application**: `http://<EC2_PUBLIC_DNS>:3000`
2. **Health Check**: `http://<EC2_PUBLIC_DNS>:3000/health`
3. **SSH Access**: `ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>`

## Managing the Deployment

### View Outputs
```bash
terraform output
```

### Update Configuration
```bash
# Make changes to .tf files
terraform plan
terraform apply
```

### Destroy Infrastructure
```bash
terraform destroy -auto-approve
```

## Monitoring and Maintenance

### Check EC2 Instance Status
```bash
# SSH into the instance
ssh ubuntu@<EC2_PUBLIC_IP>

# View Docker container logs
sudo docker logs webapp

# View application logs
sudo journalctl -u webapp.service -f
```

### Database Management
```bash
# Connect to PostgreSQL database
psql -h <RDS_ENDPOINT> -U admin -d webappdb

# View RDS metrics in AWS Console
# Go to RDS → Databases → Select your DB → Monitoring tab
```

### S3 Management
```bash
# List files in S3 bucket
aws s3 ls s3://<BUCKET_NAME>/

# Upload files to S3
aws s3 cp file.txt s3://<BUCKET_NAME>/uploads/
```

## Security Considerations

1. **Update SSH IP**: Change `ssh_ip` in `terraform.tfvars` to restrict access
2. **Database Password**: Use a strong, unique password
3. **IAM Policies**: Review and adjust IAM policies as needed
4. **Security Groups**: Regularly review security group rules
5. **Encryption**: Enable encryption for sensitive data

## Cost Management

This configuration is optimized for AWS Free Tier:

- **EC2**: t2.micro (750 hours/month free)
- **RDS**: db.t3.micro (750 hours/month free)
- **S3**: 5GB storage free
- **EBS**: 30GB total free

Monitor your usage in AWS Cost Explorer.

## Troubleshooting

### Common Issues

1. **RDS Creation Fails**:
   - Ensure `backup_retention_period = 1` for Free Tier
   - Set `storage_encrypted = false` for Free Tier
   - Use `skip_final_snapshot = true` during testing

2. **EC2 Creation Fails**:
   - Use Free Tier eligible instance types (t2.micro, t3.micro)
   - Check AMI availability in your region

3. **Application Not Accessible**:
   - Check security group rules allow traffic on port 3000
   - Verify EC2 instance is running
   - Check Docker container logs: `docker logs webapp`

4. **Database Connection Issues**:
   - Verify security groups allow EC2 to connect to RDS on port 5432
   - Check database credentials in environment variables

### Logs and Debugging

```bash
# View Terraform state
terraform show

# View specific resource
terraform state show aws_instance.app_server

# Refresh state
terraform refresh

# Debug Terraform
TF_LOG=DEBUG terraform apply
```

## Customization Options

### Scale Resources (Non-Free Tier)

```hcl
# In terraform.tfvars
ec2_instance_type = "t3.medium"
db_instance_class = "db.t3.small"
db_multi_az = true
db_backup_retention = 7
storage_encrypted = true
```

### Add SSL/TLS

1. Request an ACM certificate
2. Add Application Load Balancer
3. Configure HTTPS redirect in Nginx

### Add Auto Scaling

1. Create Launch Template
2. Configure Auto Scaling Group
3. Set up Target Tracking policies

## Cleanup

To remove all resources:

```bash
terraform destroy -auto-approve
```

**Note**: This will delete the RDS database, EC2 instance, S3 bucket, and all other resources.

## Support

For issues or questions:

1. Check AWS Service Health Dashboard
2. Review Terraform documentation
3. Check AWS CloudTrail for API errors
4. Examine CloudWatch logs for application errors

## License

This Terraform configuration is provided as-is. Modify as needed for your specific requirements.

---

**Important**: Always test in a development environment before deploying to production. Monitor costs and set up billing alerts in AWS.