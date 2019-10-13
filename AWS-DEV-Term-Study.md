# IAM (Identity and Access Management)
* One IAM User per PHYSICAL PERSON
* One IAM Role per Application
* IAM credentials **should NEVER BE SHARED**
* **Never, ever, ever, ever, write IAM credentials in code. EVER.**
* And even less, NEVER EVER EVER COMMIT YOUR IAM credentials
* **Never use the ROOT account except for initial setup.**
* **Never use ROOT IAM Credentials**


# EC2
* Renting virtual machines 

### SSH (Secure Shell)
* It is a protocol used to securely connect to a remote server/system. 
* ssh is secure in the sense that it transfers the data in encrypted form between the host and the client. 
* It transfers inputs from the client to the host and relays back the output. ssh runs at TCP/IP port 22.


### Security Groups
* It’s good to maintain one separate security group for SSH access
* **All inbound** traffic is **blocked** by default
* **All outbound** traffic is **authorised** by default

### Elastic IP
* When you stop and then start an EC2 instance, **it can change its public IP / But, if you using Elastic IP fixed Public IP** 

### EC2 Instance Launch Types
* **On Demand Instances**: short workload, predictable pricing
* **Reserved Instances**: long workloads (>= 1 year)
  * Convertible Reserved Instances: long workloads with flexible instances, 
    * can change the EC2 instance type
    * Up to 54% discount
  * Scheduled Reserved Instances: launch within time window you reserve
    * launch within time window you reserve 
    * When you require a fraction of day / week / month
* **Spot Instances**: short workloads, for cheap, can lose instances
  * Used for batch jobs, Big Data analysis, or workloads that are resilient to failures.
  * Not great for critical jobs or databases
* Dedicated Instances: no other customers will share your hardware
* **Dedicated Hosts**: book an entire physical server, control instance placement

### Amazon Machine Image(AMI)
* AMIs can be built for Linux or Windows machines
* **AMI are built for a specific AWS region**

# EBS
* Storing data on virtual drives

# ELB (EC2 Load Balancer)
* Distributing load across machines 
* An ELB (EC2 Load Balancer) is a managed load balancer
  * AWS guarantees that it will be working
  * AWS takes care of upgrades, maintenance, high availability
  * AWS provides only a few configuration knobs

### ELB 3 Types
* Classic Load Balancer (v1 - old generation) - 2009
* **Application Load Balancer** (v2 - new generation) - 2016
  * **Header : X-Forwarded-For**
  * **ALB support HTTP/HTTPS & Websockets protocols**
* **Network Load Balancer** (v2 - new generation) - 2017
  * **Forward TCP traffic to your instances**


# ASG (Auto Scaling Group)
* Scaling the services using an auto-scaling group 
* you can create and get rid of servers very quickly when you changed your applications or websites
