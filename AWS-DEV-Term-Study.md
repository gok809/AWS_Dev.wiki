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


# Route 53 (is Not much used in AWS Certification Developer Exam)
* **is a Managed DNS**(Domain Name System)
* DNS is collection of rules and records which helps clients understand how to reach a server through URLs
* The Most Common Records are :
  * A : Url to IPv4
  * AAAA: URL to IPv6
  * CNAME : URL to URL
  * Alias : URL to AWS resource
    * Alias records over CNAME for AWS resources



# RDS 
* stands for **Relational Database Service**
* managed DB service for DB use SQL as a query language.
* Postgres/ Oracle / Mysql / MariaDB / MSSQL / Aurora(AWS Proprietary database)

### Advantage over using RDS versus deploying DB on EC2
* YOU CAN NOT SSH INTO YOUR INSTANCES
* Continuous backups and restore to specific timestamp (Point in Time Restore)
* Monitoring dashboards
* Read replicas for improved read performance
  * **Replication is ASYNC**
* Multi AZ setup for DR(Disaster Recovery)
  * **SYNC replication**
  * **Increase Availability**
  * Not used for scaling 
* Maintenance windows for upgrades
* Scaling capability

### RDS Backups 
* Automatically enalbed in RDS
* Automated backups 
  * Capture transaction logs in real time
  * 7 days retention
  * Daliy full snapshot of the database
* DB Snapshots
  * Manually triggered by the user
* Retention of backup for as long as you want


### RDS Encryption
* AWS KMS -AES-256 encryption
* SSL certificates to encrypt data to RDS in flight
* To ENFORCE SSL :
  * PostgreSQL : rds,force_ssl =l in the AWS RDS Console(Parameter Groups)
  * **MySQL : **GRANT USAGE ON *.* TO 'mysqluser'@'%' REQUIRE SSL;**
* To CONNECT using SSL : 
  * Provide the SSL Trust certicate (can be download from AWS)
  * Provide SSL options when connecting to database


### RDS Security
* RDS are usually **deployed whithin a private subnet**, not in a public one 
* RDS Security works by leveraging security groups (the same concept as for EC2)
  * who can **communicate** with RDS
* IAM POLICIES help control **who can manage AWS RDS**
* can be used  to login to the database 


### RDS vs Aurora
* **Aurora**
  * is a proprietary technology from AWS (NOT OPEN SOURCED)
  * storage automatically grows in increments of 10GB, up to 64TB
  * can habe I 5 replicas while MYSQL has 5m and the replication process is faster
  * Aurora costs morre than RDS (more 20%)
  * AWS cloud optimized and claims 5x performance improvement
* Postgres and MYSQL are both supported as Aurora DB 


# ElasticCache
* get managed Redis or Memcached
* Helps reduce load off of databased for read intensiv workloads
* Helps make your application stateless
* ElastiCache is helpful for read-heavy application workloads
* Compute-intensive worloads

![RDS and Session](https://github.com/gok809/AWS_Dev/blob/master/ElastiCache.jpg)

### Redis 
* in-memory **key-value** store
* super low ltency
* Cache survive reboots by default
* Multi AZ with Automatic Failover for disaster recovery if you don't want to lose your cache data

### Memcahced
* im-memory **object** store
* Cache doesn't survive reboots

### ElastiCache Patterns
* Lazy Loading
  * Load Only When Necessary
* Write Through
  * Add or Update Cache when databse is updated
 

# AWS VPC (Tips: VPS & Regions aren't much asked dev certification at exam)
* Within a Region, you're able to create VPCs(Virtula PRivate Cloud)
### Public Subnets
* Load Balancers
* Static Websites
* Files
* Public Authentication Layers
### Private Subnets usually contains
* Web application servers
* Database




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



# CodeCommit 
* **Version Control** is the ability to understand the various changeds that happend to the code over time

### CodeCommit Security
* Auth in Git
  * SSH Keys : AWS Users can configure SSH keys in their IAM Console
  * HTTPS : Done through the AWS CLI Authentication helper or Generating HTTPS credntials
  * MFA(Multi Factor Authentication) : can be enabled for extra safety
  * IAM Policies manage user /roles rights to repositories
* Encrpytion
  * using KMS
  * Encrypted in transit (can only use HTTPS or SSH - both secure)
* Cross Account access
  * **DO NOT SHARE SSH KEYS, AWS Crednetials**
  * Use IAM ROLE in your AWS Account and use AWS STS

### CodeCommit vs GitHub
* **Similarities**
  * Both are git repositories
  * Both support code review
  * GitHub and CodeCommit can be integrated with AWS CodeBuild
  * Both supprot HTTPS and SSH method of Authentication
* **Differences**
  * Security
    * GitHub : Github Users
    * CodeCommit : AWS IAM users & roles
  * Hosted
    * Github : hosted by Github
    * Github Enterpirese : self hosted on your servers
    * CodeCommit : managed & hosted by AWS
  * UI
    * Github UI is fully featured

### CodeCommit Notifiations
* **AWS SNS or AWS Lambda or AWS CloudWatch Event Rules**
  * **AWS SNS or AWS Lambda** 
    * Deletion of branches
    * Trigger for pushes that happens in master branch
    * Notify external Build System
    * Trigger AWS Lambda function to perform codebase analysis
  * **CloudWatch EventRules**
    * Trigger for pulll request updates (created/updated/deleted/commented)
    * Commit comment events
    * goes into an SNS topic


# CodePipeline
* Source: GitHub / CodeCommit / Amazone S3
* Build : CodeBuild / Jenkins / etc..
* Load Testing : 3rd party tools
* Deploy : AWS CodeDeploy / Beanstalk / CouldFormation /ECS ..
* Visual WorkFlow
* Continuous Delivery

### CodePipeline Troubleshooting
* **AWS CloudWatch Events** which can in return create SNS Notifications

# CodeBuild
* Build instructions can be definded in code (**buildspec.yml file must be at the ROOT of your code**)
* Output logs to Amazon S3 & AWS CloudWatch Logs
* CloudWatch Alarms to detect failed builds and trigger notifiocations
* CloudWatch Events/ AWS Lambad as a Glue
* SNS Notifications
* **Builds can be defined within CodePipeline or CodeBuild itself**

### CodeBuild BuildSpec
* Phases
  * Install : install dependencies you may need for your build
  * Pre build : final commands to execute before build
  * **Build : actual build commands**
  * Post build : finishing touches (zip output for ex)

# CodeDeploy
* **Each EC2 Machine (or On Premise machine) must be running the CodeDeploy Agent**
* the agent is continuously polling AWS CodeDeploy for work to do
* CodeDeploy sends **appspec.yml** file
* Application is pulled from Github
* Ec2 will run the deployment instructions
* CodeDeploy Agent will report of success / fauilure of deployment on the instance

# CodeStar
* Helps quickly create "CICD-Redy" , project for EC2, Lambda, Beanstalk
* Issue Tracking integration with : JIRA / GitHub Issues

# CloudFormation
* is a declarative way of outlining your AWS infrastructure, for any resources
* Then CloudFormation creates those for you, in the **right order**, with the **exact configuration** that you specify

### CloudFormation Building Blocks
* Templates components
  * 1.**Resources: Your AWS Resources declared in the template (MANDATORY)**
  * 2. Paramters : the dynamic inputs ofr your template
  * 3. Mappings the static variables for your template
  * 4. Output : References to what has been created
  * 5. Conditionals : List of conditions to perform resource creation
  * Metadata

# YAML Crash Course
* **JSON is horrible for CF(CloudFormation)**
  * YAML Attributes
    * Key, Values
    * Nested Obj
    * Support Arrays
    * Multi line strings
    * Can include comments
