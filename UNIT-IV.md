# UNIT - IV: CLOUD PLATFORMS: ANEKA

Cloud Platform is a software environment that provides the necessary services and tools to develop, deploy, and manage cloud applications. It abstracts the underlying infrastructure and offers interfaces for building and running applications. 

### Relationship between cloud layers

Application Layer <- Platform Layer <- Infrastructure Layer

## Need for Cloud Platforms
* Write down your own

## Main Components of a Cloud Platform

1. Computing Resources
2. Storage services
3. Networking
4. Development Tools
5. Management servies

## Layers in Cloud Architecture
* Write down your own

## Technologies and Tools used

Cloud computing depends on several technologies and tools that help deliver computing resources and services over the internet. These technologies make cloud platforms scalable, flexible, reliable and efficient. 

## 1. Virtualization

It is a technology that allows a single physical computer to run multiple VMs, each behaving like an independent computer

### How it Works
* Physical computer provides hardware computing resources like CPU, RAM and storage
* A software layer called Hypervisor manages these resources. 
* The hypervisor creates VMs
* Each VM has it's own OS, Memory and storage. 

### Tools
* VMware
* Oracle VirtualBox
* Microsoft Hyper V

## 2. Containers
Containerization is a technology that packages an application along with it's required libraries, dependencies and configuration files into a lightweight, isolated unit called containers. Unlike VMs, Containers shares OS hosted kernel. 

### How it works
* Dev packages an application and it's dependencies into a container image
* A container engine runs that image as a container
* Multiple containers can run on the same host
* Each container operates in an isolated environment

### Tools
* Docker
* Kubernets

## 3. Web Serviecs and APIs
### Tools
* REST API
* Postman
* JSON

## 4. Networking
Cloud networking is the technology used to connect cloud resources, applications, servers and users so they can communicate and exchange data. 

### Main Components
* Virtual Networks
* IP address
* Router
* Firewall
* Load balancer
* DNS

### Tools
* AWS VPC
* Azure Virtual Network
* Cisco networking tools

## 5. Storage Systems
### Types of Cloud storage
* Object Storage: Stores data as objects with unique identifiers and metadata. Suitable for images, videos, backups and documents.
* Block Storage: Databases (fixed sized blocked)
* File storage: File system with files and folders. 

### Tools 
* Amazon S3 (Object storage)
* Amazon EBS (Block storage)
* Amazon EFS (File storage)

## 6. Autonomous/Automation Tools
These are software tools that automatically perform cloud management tasks with minimal human interaction. 

### Examples
* Terraform
* AWS Auto scaling
* Jenkins

## 7. Monitoring Tools
used to observe, measure, and analyze the performance, availability, resource utilization and health of cloud infrastructure. 

### Montioring
* CPU Utilization
* Memory Usage
* Network traffic
* Storage Usage
* Application performance

## 8. Security Tools
Cloud security tools are software applications and services used to protect cloud infrastructure, app and data from unauthorised access, cyberattacks and data breaches. 

### Major Functions

* Identify and Access Management (IAM)
* Encryption
* Firewall
* Threat Detection
* Vulnerability scanning


# Aneka Introduction & Architecture

Aneka is a cloud application platform that provides a software environment for developing, deploying and managing distributed applications across private, public and hybrid cloud environments. It is PaaS solution. It provides developers with the tools and runtime services. Aneka was developed by Manjrasoft.

## Features
1. Distributed Application development
2. Multiple Programming models - Supports tasks, thread and MapReduce programming models
3. Dynamic resource provisioning
4. Scheduling and Execution
5. Monitoring   
6. Scalability
7. Flexibility

## Architecture

![alt text](assets/AnekaArchitecture.png)

### A. Application Layer
Topmost layer that contains the application developed and executed using aneka platform

Can be developed: Scientific Apps, Data processing apps, Parameter sweep apps, Distributed apps

### B. Aneka Middleware Layer
Middle and core of the Aneka Platform. It acts as an intermediate software layer between applications and the underlying infrastructure. It manages app execution and coordinates the available resources. 

* Scheduling Service
* Execution Service
* Resource Management
* Monitoring Service
* Provisioning service - Acquires and releases computing resources according to workload requirements.

### Aneka Application Execution

1. Create Application (Supported model)
2. Submit to Aneka environment
3. Tasks identified and scheduled
4. Execute on selected resources
5. Monitor and collect results
6. Combine results and produce output. 

# Aneka Resource Provisioning & Hybrid Cloud Implementation

Resource provisioning is the process of acquiring, allocating, configuring and releasing computing resources according to the requirements of application. In Aneka, the RPS dynamically manages computing resources from private and public cloud environments to support application execution. 

### Why Resourse Provisioning?

Consider there are 5 physical machines in an organization, Normally these machines are sufficient to execute applications, Sometimes the workload increases and 5 machines are not enough, The organization needs additional computing resources, Aneka can acquire additional VMs from public cloud. When the workload decreases, the additional resources can be released. This process is called <strong>Dynamic resource provisioning </strong>

## Aneka Resource Provisioning Service

1. Identify need for additional capacity
2. Determine resource characteristics
3. Select eligible resource source.
4. Request Additional resources
5. Configure / prepare resources
6. Monitor usage
7. Release resources when no longer needed. 

## Resource Provisioning Workflow

![alt text](assets/RPSWorkflow.png)

## Hybrid Aneka Cloud Implementation

It is an implementation in which Aneka combines an organizations private cloud infrastructure with resources acquired from public cloud. It allows applications to  use private cloud resources normally and obtain additional public cloud resources whenever required. 

## Working

1. Private Cloud setup
2. Aneka Installation
3. Application submission
4. Workload monitoring
5. Resource Evaluation
6. Public cloud provisioning
7. Application execution
8. Resource release. 