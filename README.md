# CloudOps – IT Asset & Incident Management Portal

**A Cloud-Based IT Asset & Incident Management Application Built on AWS**

CloudOps is a cloud-hosted web application designed to manage IT assets and incidents through a centralized portal. The project demonstrates the deployment of a Python Flask application on AWS, integration with Amazon RDS MySQL, and implementation of security controls for protecting cloud infrastructure and database credentials.

The primary focus of this project is to understand AWS infrastructure, secure application deployment, database connectivity, IAM permissions, and cloud security best practices.

---

## Project Objectives

- Build and deploy a cloud-based IT Asset & Incident Management Portal.
- Design a secure AWS VPC with public and private subnets.
- Host the Flask application on an Amazon EC2 instance.
- Configure Amazon RDS MySQL for database management.
- Secure database credentials using AWS Secrets Manager.
- Implement IAM Roles and least-privilege access.
- Control network traffic using Security Groups and route tables.

## AWS Architecture

The project uses a segmented AWS architecture to separate application hosting from database infrastructure.

**Architecture Overview:**

- **Amazon VPC:** Provides an isolated network environment.
- **Public Subnets:** Host the application infrastructure.
- **Private Subnets:** Host the database infrastructure.
- **Internet Gateway:** Provides internet connectivity to resources in public subnets.
- **Amazon EC2:** Runs the Python Flask application.
- **Amazon RDS MySQL:** Stores application data.
- **AWS Secrets Manager:** Securely stores database credentials.
- **AWS IAM:** Controls application access to AWS services.

### Architecture Diagram

![CloudOps AWS Architecture](AWS%20CloudOps%20Architecture%20Diagram.png)

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | Amazon Web Services |
| Compute | Amazon EC2 |
| Networking | Amazon VPC, Subnets, Route Tables, Internet Gateway |
| Database | Amazon RDS MySQL 8.4 |
| Backend | Python, Flask |
| Database Connectivity | PyMySQL |
| AWS SDK | Boto3 |
| Security | IAM, Secrets Manager, Security Groups |
| Operating System | Amazon Linux |

## Security Implementation

Security was an important consideration throughout the project.

**1. Secure Database Credentials**
- Stored database credentials in AWS Secrets Manager.
- Retrieved credentials dynamically using Boto3.
- Avoided hardcoding database passwords in application source code.

**2. IAM Role-Based Access**
- Created and attached `CloudOps-EC2-Secrets-Role` to the EC2 instance.
- Granted the required permission to retrieve secrets.
- Avoided storing permanent AWS access keys on the EC2 instance.

**3. Network Segmentation**
- Separated application and database infrastructure using public and private subnets.
- Kept the RDS database in private subnets.
- Controlled communication between EC2 and RDS.

**4. Security Group Configuration**
- Restricted database access to the application EC2 Security Group.
- Controlled inbound traffic to application and infrastructure resources.
- Restricted SSH access to an authorized administrator IP.

## Application Workflow

1. A user accesses the CloudOps web application through a browser.
2. The Flask application runs on the Amazon EC2 instance.
3. The application requests database credentials from AWS Secrets Manager.
4. The EC2 IAM Role authorizes the request.
5. Boto3 retrieves the required credentials securely.
6. PyMySQL establishes a connection with Amazon RDS MySQL.
7. The application interacts with the database to manage information.

## Testing & Validation

The application and database connectivity were validated using an application health-check endpoint.

Example response:

```json
{
  "application": "CloudOps Portal",
  "database": "connected",
  "mysql_version": "8.4.13",
  "status": "healthy"
}
```

This confirmed that the Flask application could successfully communicate with the RDS MySQL database.

## Key Learnings

Through this project, I gained practical experience in:

- Designing AWS VPC architecture.
- Working with public and private subnets.
- Configuring route tables and Security Groups.
- Deploying Python applications on Amazon EC2.
- Connecting EC2 applications with Amazon RDS.
- Managing credentials using AWS Secrets Manager.
- Implementing IAM Roles and least-privilege permissions.
- Troubleshooting cloud infrastructure and database connectivity.

## Future Improvements

- Implement HTTPS using an Application Load Balancer.
- Add centralized monitoring and logging using Amazon CloudWatch.
- Introduce automated deployment using CI/CD.
- Strengthen application authentication and authorization.
- Implement automated database backups and recovery testing.

## Author

**Siddhivinayak Singh**

**Sakshi Narwade**

Artificial Intelligence & Data Science Engineer | AWS Certified Cloud Practitioner

Interested in Cloud Computing, AWS Infrastructure, Linux Administration, and Cloud Security.

🔗 GitHub: [sidvik22](https://github.com/sidvik22)

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!

**Built as a hands-on learning project to explore AWS Cloud Infrastructure, Application Deployment, and Security.**
