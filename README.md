🚀 **AWS Network Load Balancer (NLB) – High Availability Project**

Successfully designed and implemented a **highly available web application architecture** on AWS using a **Network Load Balancer (NLB)** to distribute incoming traffic across multiple backend web servers deployed in different Availability Zones.

🔹 **Architecture Highlights:**
✅ Custom VPC with public and private subnets across 2 Availability Zones
✅ Internet Gateway for internet connectivity to public resources
✅ NAT Gateway enabling secure outbound internet access for private EC2 instances
✅ Internet-facing Network Load Balancer deployed in public subnets
✅ Two Amazon Linux EC2 web servers deployed in private subnets
✅ Automated Apache installation using EC2 User Data scripts
✅ Target Group configured with HTTP health checks to continuously monitor backend server health
✅ Security Groups and Route Tables configured following AWS networking best practices

🔄 **How the Network Load Balancer Works:**
When a user opens the application's **NLB DNS name**, the request first reaches the **Network Load Balancer**. The NLB checks the health of the registered EC2 instances in its Target Group and forwards each new TCP connection to one of the **healthy web servers**. If one server becomes unhealthy, the NLB automatically stops sending traffic to it and continues routing requests only to healthy instances, ensuring high availability and fault tolerance.

💡 **Key Concepts Practiced:**
• Virtual Private Cloud (VPC) Design
• Public & Private Subnets
• Route Tables, Internet Gateway & NAT Gateway
• Network Load Balancer (Layer 4)
• Target Groups & Health Checks
• EC2 User Data Automation
• High Availability & Fault Tolerance

This project gave me hands-on experience in building a resilient AWS networking architecture that can continue serving users even if one backend server becomes unavailable.

#AWS #CloudComputing #AWSCloud #NetworkLoadBalancer #AmazonEC2 #VPC #DevOps #CloudEngineer #CloudProjects #HighAvailability #Linux #Infrastructure #Networking
