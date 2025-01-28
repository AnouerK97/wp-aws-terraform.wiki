# Documentation:

## Infrastructure Setup

The following AWS resources are set up using Terraform:

- **VPC**: Virtual Private Cloud for network isolation.
- **RDS MySQL**: Managed MySQL database for WordPress.
- **ElastiCache Redis**: In-memory caching for improved performance.
- **EC2 Instance**: Hosts the WordPress application.
- **ALB (Application Load Balancer)**: Distributes traffic to the EC2 instance.
- **AWS Certificate Manager (ACM)**: Manages SSL certificates for secure HTTPS connections.

WordPress is deployed to the EC2 instance, with the database hosted on RDS and caching enabled via ElastiCache.

## Code Strucutre

```md
wp-aws-terraform
├── deployer
│   ├── deploy.php               # Script to deploy or configure parts of the infrastructure.
│   ├── inventory.yaml.example   # Configuration of infrastructure components to manage during deployment.
│   └── nginx-site.conf          # Nginx configuration file tempalte for setting up the WordPress site.
├── terraform
│   ├── alb.tf                   # Configuration for AWS Application Load Balancer (ALB).
│   ├── ec2.tf                   # Configuration for EC2 instances.
│   ├── elasticache.tf           # Configuration for AWS ElastiCache.
│   ├── key.tf                   # Defines the SSH key pair for EC2 instance access.
│   ├── main.tf                  # Primary Terraform configuration file that ties all components together.
│   ├── outputs.tf               # Defines outputs (e.g., EC2 instance IP, database endpoint) from the Terraform run.
│   ├── rds.tf                   # Configuration for AWS RDS MySQL.
│   ├── security_groups.tf       # Configuration for security groups to control access to AWS resources.
│   ├── ssl.tf                   # SSL certificate configuration (using AWS ACM for secure HTTPS access).
│   ├── terraform.tfvars.example # Example file for setting variable values used in the Terraform configurations.
│   ├── variables.tf             # Definitions for Terraform variables.
│   └── vpc.tf                   # Defines the Virtual Private Cloud (VPC) for networking setup within AWS.
├── .gitignore                   # Specifies files to ignore in version control.
├── wp-config.php                # WordPress configuration file (used only for reference).
└── README.md                    # Documentation file for the project.
```

## Terraform Variables `terraform.tfvars`
This file contains the variable values for the Terraform configuration. The values set here are used to customize the infrastructure deployment for the WordPress application on AWS. Below are the variables with their explanations and possible values:


### 1. `vpc_cidr_block`
- **Description**: Defines the CIDR block for the Virtual Private Cloud (VPC). This is the private IP address range for resources within the VPC.
- **Possible Values**: Any valid CIDR block, typically in the private IP range. For example:
  - `"10.0.0.0/16"` **default**
  - `"192.168.0.0/16"`
  - `"172.16.0.0/12"`

### 2. `ec2_instance_type`
- **Description**: Specifies the EC2 instance type for the WordPress application server. This defines the compute resources available for the WordPress server.
- **Possible Values**: Any EC2 instance type suitable for your workload. Examples include:
  - `"t2.micro"` (low-cost, suitable for testing or small workloads & free tier compatible) **default**
  - `"t2.small"` (for light web apps)
  - `"t3.medium"` (for moderate workloads)
  - `"m5.large"` (for larger, production-grade applications)

### 3. `redis_instance_type`
- **Description**: Specifies the ElastiCache instance type for Redis, which is used for caching and improving the performance of your WordPress site.
- **Possible Values**: Similar to EC2 instance types but specific to ElastiCache. Examples include:
  - `"cache.t2.micro"` (low-cost option for testing & free tier compatible) **default**
  - `"cache.t3.small"` (for moderate caching workloads)
  - `"cache.m5.large"` (for production-grade caching)

### 4. `rds_instance_type`
- **Description**: Specifies the RDS instance type for the database server. The database will host the WordPress data.
- **Possible Values**: Choose an RDS instance type based on your database workload. Examples include:
  - `"db.t4g.micro"` (low-cost instance suitable for small workloads & free tier compatible) **default**
  - `"db.t3.small"` (for moderate workloads)
  - `"db.m5.large"` (for larger, production-grade databases)

### 5. `rds_db_name`
- **Description**: Defines the name of the database that will be created in the RDS instance.
- **Possible Values**: Any valid database name (must follow RDS naming conventions). For example:
  - `"wordpress"`
  - `"mydatabase"`
  - `"wp_db"`

### 6. `rds_username`
- **Description**: Specifies the username for accessing the RDS database. This will be used for database management and WordPress integration.
- **Possible Values**: Any valid RDS username. Commonly, it is an admin-level account:
  - `"admin"`
  - `"dbadmin"`
  - `"wordpress_user"`

### 7. `rds_password`
- **Description**: Specifies the password for the RDS database. It should be kept secure.
- **Possible Values**: Any strong password, but it must meet AWS RDS password requirements (e.g., minimum length of 8 characters, with a mix of characters, numbers, and symbols). Example:
  - `"SecureP@ssw0rd!"`

### 8. `domain_name`
- **Description**: Specifies the domain name associated with the WordPress site.
- **Possible Values**: Any valid domain name that is owned or registered. Examples:
  - `"example.com"`
  - `"wordpress.example.com"`

# Deployer `inventory.yaml` Configuration

This section documents the variables used in the `inventory.yaml` file for deploying and provisioning the WordPress application using the `deployer` script. The file contains settings for the server's configuration, deployment user, domain name, PHP version, database type, and WordPress-specific settings.

## Variables

### 1. `remote_user`
- **Description**: The user that will be used to log into the remote server during the deployment process.
- **Possible Values**: Any valid SSH user on the server, such as:
  - `"deployer"` (A dedicated user created for the deployments)

### 2. `identity_file`
- **Description**: The path to the SSH private key file used for authenticating with the server.
- **Possible Values**: A valid file path to the SSH private key, such as:
  - `"../key.pem"` (relative path to the key file)
  - `"/path/to/key.pem"` (absolute path)

### 3. `deploy_path`
- **Description**: The path on the server where the WordPress files will be deployed.
- **Possible Values**: Any valid directory path where the application will reside, such as:
  - `"/home/deployer/wordpress.example.com"`

### 4. `domain`
- **Description**: The domain name for the WordPress site. This will be used to access the deployed application.
- **Possible Values**: A valid domain name

### 5. `public_path`
- **Description**: The directory on the server where public-facing files will be stored
- **Possible Values**: Leave it empty for WordPress

### 6. `php_version`
- **Description**: Specifies the version of PHP to be installed for running WordPress.
- **Possible Values**: A valid PHP version compatible with WordPress, such as:
  - `"8.3"` (latest stable version of PHP as of writing)
  - `"8.0"`
  - `"7.4"`

### 7. `db_type`
- **Description**: Specifies the type of database to be used with WordPress. This determines which database will be installed on the server we dont need since we are going to use RDS.
- **Possible Values**: Common WordPress database types:
  - `"mysql"` (default database for WordPress)
  - `"mariadb"` (MySQL-compatible database)
  - `"postgres"` (if using PostgreSQL instead of MySQL)
  - `"none"` (if no database is required)

### 8. `site-url`
- **Description**: The URL of the deployed WordPress site.
- **Possible Values**: A valid URL:
  - `"https://wordpress.example.com/"`

### 9. `site-title`
- **Description**: The title of the WordPress site displayed on the homepage.
- **Possible Values**: Any string that represents the title of the site

### 10. `admin-email`
- **Description**: The email address of the WordPress admin user.
- **Possible Values**: A valid email address

### 11. `admin-user`
- **Description**: The username for the WordPress admin account.
- **Possible Values**: Any string to be used as the WordPress admin username

### 12. `admin-password`
- **Description**: The password for the WordPress admin account.
- **Possible Values**: A secure password string

### Example of `inventory.yaml`

```yaml
hosts:
  1.2.3.4:
    remote_user: deployer
    identity_file: ../key.pem
    deploy_path: /home/deployer/wordpress.example.com
    domain: wordpress.example.com
    public_path: " "
    php_version: 8.3
    db_type: "none"
    site-url: "https://wordpress.example.com/"
    site-title: "My Awesome WordPress Site"
    admin-email: "admin@example.com"
    admin-user: "admin"
    admin-password: "password"
```
# Considration
Scalability Consideration: Integrating EFS with WordPress

For better scalability and high availability, you can integrate Amazon EFS (Elastic File System) with your WordPress setup. This allows you to store shared content (uploads, themes, plugins) in a centralized file system, making it accessible across multiple EC2 instances deployed in different Availability Zones (AZs).