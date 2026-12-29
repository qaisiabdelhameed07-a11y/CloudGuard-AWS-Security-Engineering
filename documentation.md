
# CloudGuard – Technical Documentation

## 1. Network Infrastructure

I created a custom VPC and separated the infrastructure into public and private subnets.

![VPC](screenshots/01-vpc-creation.png)
![Subnets](screenshots/02-network-segmentation.png)

## 2. Network Routing

I configured an internet gateway and separate route tables to control internet connectivity.

![Internet Gateway](screenshots/03-internet-gateway.png)
![Public Routing](screenshots/04-public-subnet-association.png)
![Private Routing](screenshots/06-private-routing-verification.png)

## 3. Security Groups

I configured firewall rules to allow public web traffic and restrict administrative access to authorized resources.

![Public Security Group](screenshots/07-public-security-group.png)
![Private Security Group](screenshots/08-private-security-group-configuration.png)

## 4. EC2 Deployment

I deployed two Amazon Linux servers with encrypted EBS storage.

![Storage Encryption](screenshots/10-ebs-encryption-configuration.png)
![EC2 Instances](screenshots/12-ec2-deployment-success.png)

## 5. Secure Remote Access

I configured SSH ProxyJump to access the private server without exposing it directly to the internet.

![Public SSH](screenshots/13-public-ssh-connection.png)
![Private SSH](screenshots/14-private-ssh-proxyjump.png)

## 6. Network Security Testing

I tested internet isolation and verified which ports were accessible.

![Private Isolation](screenshots/15-private-internet-isolation.png)
![Public Connectivity](screenshots/16-public-internet-connectivity.png)
![Firewall Testing](screenshots/19-public-firewall-validation.png)

## 7. Web Server Deployment

I installed Apache and hosted a demonstration website.

![Apache](screenshots/17-apache-service-running.png)
![Website](screenshots/18-cloudguard-website.png)

## 8. Instance Hardening

I configured IMDSv2 and verified that metadata requests without a valid token were rejected.

![IMDSv2 Testing](screenshots/21-imdsv2-security-validation.png)

## 9. IAM Least Privilege

I created a restricted IAM role that allows the public server to publish logs without unnecessary AWS permissions.

![IAM Policy](screenshots/22-iam-least-privilege-policy.png)
![IAM Role](screenshots/23-iam-role-created.png)
![Authorization Testing](screenshots/28-iam-least-privilege-validation.png)

## 10. Centralized Logging

I created a CloudWatch log group and successfully delivered a manually generated security event.

![CloudWatch](screenshots/25-cloudwatch-log-group.png)
![Security Event](screenshots/27-cloudwatch-security-event.png)

## Conclusion

This project helped me gain practical experience in securing AWS infrastructure and testing security controls in a controlled lab environment.
