> **This Wiki is referred to AWS Certified Developer Slides 2.0.pdf by stephane.**
> **이 문서는 Stephane의 AWS Certified Developer Slides 2.0.pdf을 참조하고 있습니다.**
> **한글번역 및 각 시스템별 사용방법에 대해서는 추후에 업로드할 예정입니다.**

# IAM (Identity and Access Management)
* **IAM is a Global Services(encompasses all regions)** 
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

# ELB (EC2 Load Balancer)
* Distributing load across machines 
* Provide SSL termination (HTTPS) for your websites
* provide a static **DNS Name** we can use in our application
* An ELB (EC2 Load Balancer) is a managed load balancer
  * AWS guarantees that it will be working
  * AWS takes care of upgrades, maintenance, high availability
  * AWS provides only a few configuration knobs

### Health Checks
* Health Checks are crucial for Load Balancers
* They enable the load balancer to know if instances it forwards traffic to are available to reply to requests

### ELB 3 Types
* Classic Load Balancer (v1 - old generation) - 2009
* **Application Load Balancer** (v2 - new generation) - 2016
  * **Header : X-Forwarded-For**
  * **ALB support HTTP/HTTPS & Websockets protocols**
  * **Stickiness can be enabled at the target group level**
  * **ALB can route on based on hostname / path**
* **Network Load Balancer** (v2 - new generation) - 2017
  * **Forward TCP traffic to your instances**
  * **Handle millions of request per seconds**


# ASG (Auto Scaling Group)
* Scaling the services using an auto-scaling group 
* you can create and get rid of servers very quickly when you changed your applications or websites
* **if your ASG is unHealthy status will terminated your EC2 instance**

### Auto Scaling Alarms
* DOES Not Alarm CPU capacity
* It is possible to scale an ASG based on CloudWatch alarms
  * Metrics are computed for the overall ASG instances
* Based on the alarm:
  * We can create scale-out policies (increase the number of instances)
  * We can create scale-in policies (decrease the number of instances)

### Auto Scaling New Rules 
* It is now possible to define ”better” auto scaling rules that are directly managed by EC2
  * Target Average CPU Usage
  * Number of requests on the ELB per instance
  * Average Network In
  * Average Network Out

### Auto Scaling Custom Metric
* We can auto scale based on a custom metric (ex: number of connected users)


# EBS (Elastic Block Store)
* Storing data on virtual drives

### EBS Volume
* **An EC2 machine loses its root volume (main drive) when it is manually terminated.** 
* **a network drive you can attach to your instances while they run**
* It allows your instances to persist data 
* **It’s a network drive** (i.e. not a physical drive)
  * It can be detached from an EC2 instance and attached to another one quickly
* **It’s locked to an Availability Zone** (AZ)
  * **An EBS Volume in us-east-1a cannot be attached to us-east-1b**
* **Have a provisioned capacity** (size in GBs, and IOPS)
  * You can increase the capacity of the drive over time

* **EBS Volumes come in 4 types**
  * GP2 (SSD): General purpose SSD volume that balances price and performance for a wide variety of workloads
  * IO1 (SSD): Highest-performance SSD volume for mission-critical low-latency or high- throughput workloads
  * ST1 (HDD): Low cost HDD volume designed for frequently accessed, throughput- intensive workloads
  * SC1 (HDD): Lowest cost HDD volume designed for less frequently accessed workloads

* **EBS Volume Resizing**
  * You can resize the EBS volumes
  * You can only increase the EBS volumes: 
    * Size / IOPS (only in IO1)
  * After resizing an EBS volume, you need to repartition your drive

* **EBS Snapshots**
  * Snapshots only take the actual space of the blocks on the volume
  * If you snapshot a 100GB drive that only has 5 GB of data, then your EBS snapshot will only be 5GB
  * Snapshots are used for :
    * Backups
    * Volume migration : 
      * Resizing a volume down
      * Changing the volume type
      * Encrypt a volume
    
* **EBS Encryption**
  * Data at rest is encrypted inside the volume
  * All the data in flight moving between the instance and the volume is encrypted
  * All snapshots are encrypted
  * All volumes created from the snapshot
  * Encryption has a minimal impact on latency
  * EBS Encryption leverages keys from KMS (AES-256)


# Elastic Beanstalk
* is Free but you pay for the underlying instances

### 3 architecture Models :
* **Single instance deployment** : Good for dev
* **LB + ASG (LoadBalancer, Auto Scaling Group)** : great for production or pre-production web applications
* **ASG Only** : great for non-web apps in production (workers, etc..)

### 3 Components
* Application
* Application version: each deployment gets assinged a version
* Environment name (dev,test,prod..etc) : free naming 

* Support for many Platforms: 
  * Go
  * Java
  * .Net on IIS
  * Node.js
  * PHP ..

### How to Elastic Beanstalk Get Started ?
* 1. Select a Platform
* 2. Upload an Application or Use a Sample
* 3. Run it
* If you created Beanstalk about Sample Files, you can see **Automatically Created Amazon S3 Bucket && Ec2 Instance** 

### Requirements and Attention when you using Beanstalk
* **A Zip file containing your code must be deployed.**
* All the parameters set in the Ui can be configured with code using files
  * Requirements : 
    * **.ebextensions/ directory in the root of source code**
    * YAML / JSON Format
    * .config extensions (**ex: logging.config**)
    * Describe dependencies
    * Each EC2 machine resolves dependencies**(SLOW)**    

### Elastic Beanstalk Deployment Modes **(popular question from the exam!!)**
* **All at once(deploy all in one go)** : fastest, but Instances aren't available to serve traffic for a bit (downtime), **No Cost**
* **Rolling** : update a few instances at a time (bucket), and then move onto the next bucket once the first bucket is healthy, **No Cost**
* **Rolling with additional batches** : like rolling, but spins up new Instances to move the batch (so that the old application is still available), **Small Cost, Nice for Prod environment** 
* **Immutable** : spins up new instances in a new ASG, deploys version to these instances, and then swaps all the instances when everything is healthy, **Expensive**
* **Blue / Green** : 
  * Blue : **Old Version** EnvironMent
  * Green : **New Version** EnvironMent
  * **Using Amazon Route 53** / Route 53 can be setup using weighted policies to redirect a little bit of traffic to the stage environment
  * 0 DownTime and relaes Facility
  * Using Beanstalk *Swap URLs* when done with the environment test
  * Change domain

[https://github.com/gok809/AWS_Dev/blob/master/Elastic%20Beanstalk%20Types%20(1).jpg]

![](https://github.com/gok809/AWS_Dev/blob/master/Elastic%20Beanstalk%20Types%20(1).jpg)


### Beanstalk with HTTPS
* Load the SSL certificate onto the Load Balancer
* Can be done from the Console
* Can be done from code : .ebextensions/securelistener-alb.config
* SSL Certificate can be  provisioned using ACM(**AWS Certificatie Manager**) or CLI
* Must configure a security group rule to allow incoming port 443 (HTTPS Port)

### Beanstalk LifeCicyle Policy
* Elastic Beanstalk **can store at most 1000 application versions**
* If you get 1000 over application versions , you WILL NOT BE ABLE TO DEPLOY ANYMORE
* Based on Time : Old Versions are removed
* Based on Space : when you have too many versions
* Version CAN NOT DELETE NOW


