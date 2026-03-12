# PHP Website Deployment with MySQL on AWS using Network Load Balancer

## Project Overview
This project demonstrates deploying a **PHP website** connected to a **MySQL database** in a **secure VPC architecture** on AWS, with a **Network Load Balancer (NLB)** for high availability and scalability.

### Architecture
- **VPC:** Custom VPC with 2 Public Subnets and 2 Private Subnets.
- **Web Servers:** Hosted in Public Subnets (EC2, PHP installed).
- **Database:** RDS MySQL hosted in Private Subnets.
- **Load Balancer:** Network Load Balancer (NLB) for distributing traffic across web servers.
- **Domain Name:** Pointed to NLB DNS.

### Steps Performed
1. **VPC Creation**
   - Created custom VPC with public and private subnets.
   - Configured routing tables:
     - Public subnets → Internet Gateway
     - Private subnets → No internet access (RDS internal)
2. **EC2 Web Servers**
   - Launched in public subnets.
   - Installed PHP, Apache/Nginx.
   - Connected to MySQL database in private subnet.
3. **RDS MySQL**
   - Created in private subnet.
   - Configured security group to allow access only from web servers.
4. **Target Groups**
   - Created for web servers (protocol: TCP, port: 80/443).
5. **Network Load Balancer**
   - Created NLB.
   - Targeted web server group.
   - Domain name pointed to NLB DNS.
6. **Access**
   - Successfully accessed PHP website via domain name.

### Important Notes
- RDS is **private**, inaccessible from public internet.
- All web traffic is handled via NLB.
- Security groups properly configured for best practice.