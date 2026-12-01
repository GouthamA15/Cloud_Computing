# UNIT - I: CLOUD COMPUTING

Cloud computing is defined as a model for enabling convenient, on-demand network access to a shared pool of configurable computing resources like networks, servers, storage, applications and services that can be rapidly released with service provider interaction.

## The Problem that Cloud Computing Solves

### The Old Way:

- Companies had to purchase physical servers, storage devices, and networking equipment.
- This required a large upfront investment known as Capital Expenditure (CapEx).
- Peak usage had to be estimated in advance often leading to over-provisioning and wasted resources.

### The New Way:

- Hardware is no longer purchased, computing resources are rented from cloud providers such as AWS, Google or Microsoft.
- Costs shift from large upfront investment to pay-as-you-go Operational Expenditure model.
- Resources can be provisioned instantly without long waiting periods.

<br>

## CLOUD ARCHITECTURE

Cloud computing architecture refers to the components and sub-components required for cloud computing:

![cloud architecture](assets/cloud_architecture.png)

### Steps:

- <strong>Frontend: </strong> Includes user interfaces and client devices. Thin clients use web browsers for simple access, while fat clients provide advanced features + better user access by having software installed in the computer locally.
- <strong>Internet: </strong> Provides access to cloud services through the Internet, Intranet, and Intercloud for smooth communication, connectivity, and data transfer.
- <strong>Backend: </strong> Consists services and storage systems that handles data processing, application management, and data storage in cloud.

Application -> Service -> Runtime Cloud -> Storage -> Infrastructure

<br>

## Characteristics

There are five fundamental characteristics:

- <strong>On-Demand Self-Service: </strong> Users can create and manage resources anytime without provider support
- <strong>Broad Network Access: </strong> Services can be accessible over internet through various devices.
- <strong>Resource Pooling: </strong> Resources are shared amoung multiple users and assigned as needed.
- <strong>Rapid Elasticity: </strong> Resources can quickly scaled up or down based on demand.
- <strong>Measured Service: </strong> Users pay only for the resources they use.

## Roots of Cloud Computing

Cloud computing evolved from several earlier computing technologies and concepts, These technologies provided the foundation for today's cloud computing environment.

1. <strong>Mainframe Computing (1960s): </strong> A Large powerful central computer was used to process data and perform calculations for multiple users through connected terminals.
1. <strong>Client-Server Computing (1980s): </strong> Computing tasks were divided into two systems: The client which request services, and server which provides services and resources.
1. <strong>Distributed Computing (1990s): </strong> Multiple independent computers connected through a network work together to complete tasks and shares resources.
1. <strong>Grid Computing (2000s): </strong> Computers located in different places combine their computing power to solve large and complex problems
1. <strong>Utility Computing (early 2000s): </strong> Computing resources such as storage and processing power are provided based on usage, where users pay only for the resources they consume.
1. <strong>Virtualization (2005 onwards): </strong> A single physical computer is divided into multiple VMs, allowing different OS and Applications to run independently on same hardware.
1. <strong>Cloud Computing (2010 onwards): </strong> Computing resources such as servers, storage, databases and software are delivered over the internet whenever required, usually on a pay-as-you-use basis.

## Advantages

- Reduced Infrastructure Cost
- High availability and reliability
- Scalability and elasticity
- Faster Deployment
- Security and Compliance.

## Real World applications

- Email Services
- E-Commerce (Amazon, Flipkart)
- Online storages (Google Drive, OneDrive)
- Video Streaming
- Education (Online learning platform)
  <br>

## Layers of Cloud Computing

Cloud computing is organized into different layers, where each layer provides specific services to the layer above it:

![alt text](assets/LayersOfCC.png)

### 1. <strong>Application Layer: </strong>

- Provides software to users over Internet
- Examples: Gmail, Facebook, YouTube, MS Office, DropBox etc.
- Benefits: No installation, auto updates, anytime access

### 2. <strong>Platform Layer: </strong>

- Provides Environment for developers, testing and developing applications
- Services: OS, Databases, Middleware, Dev Tools.
- Examples: Google App Engine, Asure App services

### 3. <strong>Infrastructure Layer: </strong>

- Provides fundamental computing resources.
- Resources: VMs, Storage, Networking, Load balancers, Firewalls.
- Examples: Amazon EC2, Azure VMs

### 4. <strong>Physical Hardware Layer or Datacenter Layer: </strong>

- This is the Lowest Layer consisting of physical resources.
- Includes: Physical servers, storage, networking equipment, data centers
- Maintained by cloud providers.

<br>

# Types of Cloud Computing (Deployment Models)

Cloud deployment models define who owns and manages the cloud infrastructure and who can access it.

## 1. Public Cloud

![alt text](assets/PublicCloud.png)

A public cloud is owned and managed by a third-party cloud service provider over the internet and shared among multiple customers.

<strong>Examples: </strong> Amazon Web Service (AWS), Microsoft Azure, Google Cloud.

## Characteristics

- Accessible over the Internet
- Pay-as-you-use Model
- Highly scalable
- No infrastructure maintenance.

## Advantages

- Low Cost
- Easy Deployment
- Unlimited Scalabilty
- Global Accessibility

## Disadvantages

- Limited control over infrastructure
- Potential Security concerns for sensitive Data

<br>
<br>

## 2. Private Cloud

![alt text](assets/PrivateCloud.png)

A Private Cloud is a cloud environment dedicated to a single organization. It's infrastructure is used exclusively by that organization and can be managed internally or by Third party provider.

<strong>Examples: </strong> VMware Private Cloud, Open Stack Deployments

## Characteristics

- Exclusive Access
- Greater Security
- Better control
- Customized Infrastructure

## Advantages

- High Security
- Better compliance
- Greater performance control

## Disadvantages

- High installation cost
- Requires skilled administrators

<br>
<br>

## 3. Hybrid Cloud

![alt text](assets/HybridCloud.png)

A Hybrid cloud is the combination of two or more different cloud environments, usually public and private clouds, that work together to share data and applications.

<strong>Examples: </strong> Retail (ERP on private + web apps on public), Banking (private core + public for scale)

## Characteristics

- Combination of public and private cloud
- Workloads can move between environments
- Secure connectivity required

## Advantages

- Flexibility
- Improved disaster recovery
- Cost optimization
- Better workload distribution

## Disadvantages

- Complex Management
- Integration challenges
- Higher networking requirements

## 4. Community Cloud

![alt text](assets/CommunityCloud.png)

A Community Cloud is a cloud environment shared by Multiple organizations that have common requirements, such as security, polices or operational needs.

<strong>Examples: </strong> Universities, Government departments, Research Organizations.

## Characteristics

- Shared by Organizations with common requirements
- Managed collectively or by third-party

## Advantages

- Cost sharing
- Better collaboration
- Enhanced security for participating organizations.

## Disadvantages

- Limited Scalability
- Shared governance complexity

## Comparison between Development Models

| Parameter   | Public Cloud         | Private Cloud              | Hybrid Cloud              | Community Cloud         |
| ----------- | -------------------- | -------------------------- | ------------------------- | ----------------------- |
| Ownership   | Third-Party Provider | Single Organization        | Combination               | Group of Organizations  |
| Access      | Open over Internet   | Restricted to Organization | Both Public & Private     | Restricted to Community |
| Cost        | Low (Pay-as-you-go)  | High (Setup & Maintenance) | Optimized                 | Shared Cost             |
| Control     | Low                  | High                       | Moderate to High          | Moderate                |
| Scalability | Very High            | Limited                    | High                      | Limited to Community    |
| Security    | Moderate             | High                       | High (if well maintained) | High (within Community) |

<br>
<br>

# Cloud Computing Infrastructure Management (CIM)

CIM is the process of monitoring, controlling and maintaining cloud computing resources such as servers, storages, networks and virtual machines to ensure that cloud services operate efficiently. 

It helps organizations manage their cloud infrastructure, allocate resources according to the requirement, maintain security and reduce operational cost.

## <strong>Components of CIM </strong>
### 1. Compute Resource Management: 
* It deals with managing computing resources such as physical servers, VMs and processing power. 
* It ensures that sufficient computing resources are available to run application. 
* Containers and container orchestration environments like Docker, Kubernets etc. 
* Resources can be allocated, scaled up or down and released based on application load and performance needs. 

### 2. Storage Resource Management: 
* It deals with managing storage resources used to store files, databases, and application data. 
* It ensures that data is stored securely and can be accessed whenever required. 
* It also involves backups, recovery and stroage allocations. 
* Storage services offer high availability, durability, scalability and various access models (block, file, object storage).

### 3. Networing Resource Management: 
* It manages network connections and communication between cloud resources.
* It ensures reliable data transfer between servers, applications and users. 
* It also handles network configuration, traffic management, and connectivity. 

### 4. Virtualization Management
* It manages VMs and Virtualized resources created using physical hardware.
* It allows multiple VMs to operate on a single server. 
* It helps improve hardware utilization and resource sharing. 

## Major Functions of CIM
* Resource Provisioning
* Monitoring and Performance Management
* Load Balancing
* Auto Scaling
* Security and Access Control
* Backup and Disaster Recovery
* Cost Management

<br>
<br>


# Challenges and Risks in Cloud Computing
## Major Challenges in Cloud computing: 
* Security: Unauthorized access, data breaches, account compromises and malicious activities
* Privacy: Student sensitive information, Business info, Financial info etc.
* Availability: Client -> Cloud Service -> Application data
* Performance: How fast the application on the cloud is.
* Cost Management: Compute usage, Storage usage, Network usage, Idle resources.
* Cloud Migration

## Cloud adoption risk analysis
Before adopting cloud computing, an organization should consider: 

security -> privacy -> cost -> performance -> availability -> compliance -> vendor dependency

<br>
<br>

# Broad Approaches to Migrating Into Cloud

Cloud migration is the process of moving application data, computing resources or IT workloads from an existing local environment to cloud environment. This includes: Application, database, servers, and storage.

## Why Organizations Migrate to Cloud?
* Scalability
* Reduced Infrastructure Management
* Faster Deployment
* Access to Cloud services and features
* Reduced Costs
* Improved Availability

## Broad Approaches to Cloud Migration.
* <strong>Move With Minimal Changes:</strong> Lift and Shift to cloud with little or no modifications
* <strong>Modify and Move:</strong> Make some changes to application before migration
* <strong>Redesign/Rebuild:</strong> Redesign the application for cloud-native architecture.
* <strong>Replace with Cloud service:</strong> Replace with a cloud based SaaS or Managed service/
* <strong>Retain:</strong> Keep the application on premises if migration is not suitable.

## Seven-Step Model of Migration into a Cloud

### 1. <strong>Access</strong>
* Identify Existing applications, servers, databases, storages and networks. 
### 2. <strong>Analyze</strong>
* Analyze Dependencies, resource needs, performance, security and migration suitability.
### 3. <strong>Plan</strong>
* Develop Migration Plan, timeline, resource plan, backup strategy and risk plan.
### 4. <strong>Select</strong>
* Select cloud model, service model, and appropiate cloud services (computer, storage, databases)
### 5. <strong>Prepare</strong> 
* Prepare cloud environment: Accounts, Networks, Security, Storage and access.
### 6. <strong>Migrate</strong> 
* Migrate application, database, data and configuration to the cloud
### 7. <strong>Validate and Optimize</strong>
* Test Functionality, Performance, Security, and Data. Optimize resources and costs. 