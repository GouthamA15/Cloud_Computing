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


