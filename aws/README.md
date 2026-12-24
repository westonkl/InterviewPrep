# AWS :cloud:

[← Back to main Interview Prep guide](../README.md)

<img align="right" width="90" src="https://upload.wikimedia.org/wikipedia/commons/9/93/Amazon_Web_Services_Logo.svg">

## Table of Contents
- [Amazon Web Services / Cloud Data Principles](#amazon-web-services--cloud-data-principles)
- [Core AWS Services](#core-aws-services)
- [NACL vs Security Group](#nacl-vs-security-group)
- [Cloud Service Models & Well-Architected Framework](#cloud-service-models--well-architected-framework)

------------------------------------------------------

## Amazon Web Services / Cloud Data Principles

> :cloud: I took the [AWS cloud practioner ceritification](https://aws.amazon.com/certification/certified-cloud-practitioner/) and [passed](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A6847536534841802752) after two days of studying mainly using resources provided by AWS. This is the easiest AWS certification, but there are a lot of general pieces of knowledge needed to pass it.

**What the Cloud is:** servers that are accessed over the internet, and the software and databases that run on those servers.  

**Serverless:** an AWS architectural design principle based, where developers focus on the applications that they want to put into AWS resources, and serverless solutions such as AWS Lambda will then interpret the application and provision the compute and storage power required for execution.

## Core AWS Services

**Virtual Private Cloud (VPC):**
a plot of virtual space within the Amazon Cloud to work within. A user or account may have many VPCs, but must have at least one VPC to act as a designated workspace to house your AWS cloud resources. VPC is a backbone principle of AWS cloud architecture, and they can connect to one another to create private and public networks.  
VPC has 4 main subcomponents 
- SUBNET: a network inside an IP network. 
- INTERNET GATEWAY: connection between your VPC and the internet
- ROUTE TABLE: contains a set of rules, called routes, that are used to determine where network traffic from your subnet or gateway is directed.
- NETWORK ACCESS CONTROL LIST (NACL)

**Elastic Compute Cloud (EC2):** a scalable computing capacity or virtual machine (VM) powered by AWS. A backbone resource of AWS that supports application hosting, remote network logins and gateways, database hosting and more.

**Simple Storage Service (S3):** has a simple web services interface that you can use to store and retrieve any amount of data, at any time, from anywhere on the web. This data is stored in buckets, and you pay as you go for the size of storage you need. S3 is not able to be queried like a database and is not designed for frequent or mass request access. S3 buckets can be used to house the files such as HTML, JS, and CSS for a static web site, and then host that static website.

**Relational Database Service (RDS):** RDS makes it easy to set up, operate, and scale a relational database in the cloud. It provides cost-efficient and resizable capacity while automating time-consuming administration tasks such as hardware provisioning, database setup, patching and backups. It frees you to focus on your applications so you can give them the fast performance, high availability, security and compatibility they need. Amazon RDS is available on several database instance types - optimized for memory, performance or I/O - and provides you with six database engines to choose from, including Aurora, PostgreSQL, MySQL, MariaDB, Oracle Database, and SQL Server.

**Elastic Block Store (EBS):** is a block-storage service designed for use with Amazon Elastic Compute Cloud (EC2) for both throughput and transaction intensive workloads at scale. A broad range of workloads, such as relational and non-relational databases, enterprise applications, containerized applications, big data analytics engines, file systems, and media workflows are deployed on Amazon EBS. You may only mount one EC2 to an EBS at a time. Designed for mission-critical systems, EBS volumes are replicated within an Availability Zone (AZ) and can easily scale to petabytes of data. Also, you can use EBS Snapshots with automated lifecycle policies to back up your volumes in S3, while ensuring geographic protection of your data and business continuity.

**Elastic File System (EFS):** a network file system (NFS), that is scalable and fully managed by AWS. Amazon EFS is designed to provide massively parallel shared access to thousands of Amazon EC2 instances. Customers can use EFS to lift-and-shift existing enterprise applications to the AWS Cloud. Other use cases: big data analytics, web serving and content management, application development and testing, media workflows, database backups, and container storage. EFS is a regional service storing data within and across multiple (AZs) for high availability and durability. Amazon EC2 instances can access your file system across AZs, regions, and VPCs, while on-premises servers can access using AWS Direct Connect or AWS VPN. Not supported for Windows EC2 Instances.

**FSx:** see above EFS. Comparable to EFS but built on Windows Server and supports Windows EC2, Linux, and MacOS Compute Instances.

**Identity and Access Management (IAM):** AWS Identity and Access Management (IAM) enables you to manage access to AWS services and resources securely. Using IAM, you can create and manage AWS users and groups, and use permissions.

**AWS Lambda:** is a serverless compute service that lets you run code without provisioning ormanaging servers, creating workload-aware cluster scaling logic, maintaining event integrations, or managing runtimes. Just upload your code as a ZIP file or container image, and Lambda allocates compute execution power and runs your code based on the incoming request or event. You can set up your code to automatically trigger from 140 AWS services or call it directly. You can write Lambda functions in any language and use both serverless and container tools, such as AWS SAM or Docker CLI, to build, test, and deploy your Functions.

**Amazon SageMaker:** is a fully-managed service that enables data scientists and developers to quickly build, train, and deploy machine learning models at any scale.  

## NACL vs Security Group

NACL |Security Group
------------ | -------------
NACL can be understood as the firewall for the subnet | Security group can be understood as a firewall to protect EC2 instances
Stateless, meaning any change applied to an incoming rule isn’t automatically applied to an outgoing rule | Stateful, any changes which are applied to an incoming rule is automatically applied to an outgoing rule

What are the different types of EC2 instances?  
There 5 different types of EC2 instances: general purpose, compute-optimized, memory-optimized, storage-optimized, accelerated computing. Know each.

## Cloud Service Models & Well-Architected Framework

**IaaS:** Infastructure as a Service -using virtual resources  
**PaaS:** Platform as a Service -a platform for an end user to manage applications  
**SaaS:** Software as a Service -on demand software  
**FaaS:** Function as a Service -manage functions  
**DaaS:** Data as a Service  

What are the **6 pillars** of the AWS Well-Architected Framework?  
- Operational Excellence
- Security
- Reliability
- Performance Efficiency
- Cost Optimization
- Sustainability
  
Can you explain the concept of serverless?

----------------------------

[Link to top](#table-of-contents) | [← Back to main guide](../README.md)
