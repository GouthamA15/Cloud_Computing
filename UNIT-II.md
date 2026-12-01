# UNIT - II: PARALLEL AND DISTRIBUTED COMPUTING

## Parallel Computing

Parallel Computing is a computing technique in which multiple processors or CPU cores execute different parts of single problem simultaneously to complete the task faster often in a single system. 

Instead of executing an entire task using one processor, the task is divided into smaller parts, and multiple processors work on those parts at the same time. 

## Advantages
1. Faster execution of complex tasks
2. Better utilization of multiple processors
3. Reduces the time required for large computations. 
4. Useful for scientific simulations and data processing. 


## Distributed Computing

It is a computing technique in which multiple independent computers connected through a network communicate and work together to complete a task or provide a service.

Each Computer has it's own processor, memory and OS. They communicate each other by exchanging data over a network. 

<strong>Example: </strong> Google Search uses multiple interconnected computers and servers to process search requests, store information and deliver results to the user.

## Advantages
1. Resource sharing between multiple computers.
2. High scalability by adding more computers.
3. Improved reliability through redundancy. 
4. Supports geographically distributed applications.


## Difference Betweem Parallel & Distributed Computing

|Parameter| Parallel Computing  |	Distributed Computing |
|---------| ------------------- | --------------------- |
|Work|Multiple processors work on a task simultaneously.|	Multiple independent computers work together.|
|Memory|Processors may share memory. |	Each computer generally has its own memory.|
|Where|Usually operates within a single computer or tightly coupled system. |	Operates across multiple network-connected computers.|
|Communications|Communication can happen through shared memory. |	Communication happens through a network.|
|Focus|Focuses on increasing computational speed. |	Focuses on resource sharing, scalability and reliability.|
|Overhead|Communication overhead is generally lower in shared-memory systems. |	Network communication introduces additional overhead.|
|Examples|Multicore processor. | Distributed database system. |

<br>

# Elements of Parallel Computing

### 1. Problem: 
A problem is the main task or computational work that needs to be solved using parallel computing. The problem should be suitable for division into smaller parts so that multiple processors can work on it simultaneously. 

### 2. Decomposition
A large problem is divided into smaller independent tasks that can be executed in parallel. There are two common approaches: Data Decomposition and Task Decomposition. 

### 3. Tasks
A Task is a smaller unit of work obtained after decomposing a large problem. Each task performs specific operation and contributes to solving overall problem.

### 4. Processes/Threads
Processes and Threads are execution units responsible for performing tasks in parallel. Process is a independent program in execution with it's own memory space and resources. Thread is a smaller execution unit within a process, Multiple threads can share the same process memory. 

### 5. Processing Elements
Processing Elements are the actual hardware units that execute tasks in parallel, They may include CPU cores, processors, or GPUs. 

### 6. Communication
It is the process of exchanging the data or information between different processes or threads during parallel execution. It allows processing units to share intermediate results and coordinate their work. 

### 7. Synchronization
It is the process of coordinating multiple processes or threads to ensure they execute in the correct order and access shared resources safely. 

### 8. Result
The result is the final output obtained after combining the outputs of individual tasks. 

<br>

# Hardware Architecture of Parallel Processing

Hardware Architecture for parallel processing refers to the physical organization of processors, memory and other hardware components that allow multiple operations to execute simultaneously. 

It determines how processors access memory, communicate with each other and perform parallel tasks. There are five important architecture in your syllabus: 

## 1. Shared-Memory System
![alt text](assets/SharedMemory.png)

All Processors can read and write from the shared memory, allowing them to exchange information easily. 

### Working
* Multiple processors are connected to a common memory. 
* Each processor executes different tasks simultaneously. 
* They communicate by reading and writing shared data.
* Sychronization mechanisms are used to prevent conflicts while accessing shared memory. 

### Advantages
* Easy Communication between processors
* Faster data sharing
* Easier programming compared to distributed memory systems. 

### Disadvantages
* Multiple processes accessing same memory can cause contention.
* Scalability may be limited
* Requires Synchronization to avoid data conflicts. 

<br>

## 2. Distributed Memory System 

![alt text](assets/DistributedMemory.png)

It is a parallel processing architecture in which each processor has it's own private memory, and processors communicate with each other through a network or interconnected system. 

### Working 
* Each processor has it's own local memory.
* Each processor executes it's assigned tasks
* Processors exchange the data through message passing. 
* The partial results are combined to produce the final output. 

### Advantages
* Highly Scalable.
* Each processor has independent memory. 
* Suitable for large computational problems

### Disadvantages
* Communication between processors is slower than accessing lower memory. 
* Programming is more complex.
* Data exchange requires message passing. 

<br>

## 3. Multicore Processor

![alt text](assets/MulticoreMemory.png)

It is a single physical CPU chip that contains two or more independent processing cores, allowing multiple instructions or tasks to execute simultaneously. 

### Working
* A single CPU chip contains multiple cores
* Each core can execute a separate thread or task
* Cores can share certain resources such as cache or main memory. 
* Multiple tasks can be executed simultaneously. 

### Advantages
* Improved processing speed
* Supports multitasking
* Provides better performance with lower power consumption than simply increasing clock speed in many workloads. 

### Disadvantages
* Performance depends on whether software supports parallel execution. 
* More cores can increase hardware complexity and heat
* Shared resources can become bottlenecks. 

<br>

## 4. Multiprocessor System

![alt text](assets/Multiprocessor.png)

A Multiprocessor system is a computer system that contains two or more physical processors (CPUs) working together to execute multiple tasks simultaneously. These processors generally share system resources such as main memory and I/O devices. 

### Working
* Multiple physical CPUs are connected within a computer system. 
* Each processor executes different tasks
* Processors communicate through shared memory or a interconnection system. 

### Advantages 
* High processing capabilities
* Supports multiple tasks simultaneously
* Improves system throughput. 

### Disadvantages
* Higher hardware cost
* More complex system design
* Requires coordination between two processors. 

## 5. Cluster Computing 

![alt text](assets/ClusterComputing.png)

Cluster computing is a computing architecture in which multiple independent computers are connected through a high speed network and work together as a single computing system. Each computer is a cluster called Node. The nodes cooperate to perform large tasks and provide reliable services. 

### Working

* Multiple computers are connected through a network
* Each computer has it's own resources like memory, and OS. 
* Tasks are distributed among different nodes.
* Results are collected and combined. 
* if one node fails, other nodes may continue working, depending on the cluster configuration. 

### Advantages

* High performance through combined computing power. 
* Scalability by adding more computers
* Improved availability and cost efficient compared to large supercomputing systems.

### Disadvantages

* Network communication can introduce delays
* Requires cluster management software
* Configuration and maintenance can be complex. 

<br>
<br>

# Distributed Computing Architecture 

A Distributed System is a collection of independent computers connected through a network that communicate and coordinate with each other to achieve a common goal. Each computer works independently but cooperates with other computers to provide services or complete tasks.

## Components of Distributed Computing

### 1. Node:
A Node is an individual computing device or computer in distributed system that participates in processing tasks, storing data or providing services. 

### 2. Network: 
A network is the communication infrastructure that connects different nodes and allows them to exchange data and information. It enables nodes to communicate with each other regardless of their physical location. 

### 3. Processes
A process is a program that is currently getting executed on a node. In distributed systems, Multiple processes runs on different nodes and cooperate to perform tasks. Each process performs specific operation and communicates with each other processes when required. 

### 4. Middleware
Middleware is a software layer that acts as an intermediate between distributed applications and the underlying OS and network infrastructure. It helps different applications and systems communicate and exchange information even when they use different technologies or platforms. 

### Functions
* Provides communication between distributed applications. 
* Handles data exchange and message transmission
* Supports security and authentication. 
* Hides some underlying system and network complexity. 

### 5. Distributed Data
It refers to data that is stored, managed and accessed across multiple computers or locations within a distributed system. Instead of storing all informations on a single computer, data may be distributed among multiple servers. 

### 6. Communication Mechanisms
It refers to the methods or techniques used by processes running on different nodes to exchange information and messages. They allow different parts of a distributed system to communicate and share data. 

Common Communication Mechanisms Includes: 
* Message Passing
* Remote Procedure Call
* Message Queues.

### 7. Coordination Mechanisms
Coordination Mechanisms are the techniques used to manage and synchronize the activities of multiple processes or nodes in a distributed system. 

### Functions
* Synchronize the execution of processes
* Coordinate the access to shared resources.
* Maintain consistency of distributed data. 
* Manage task execution and dependencies. 

<br>

# Architecture Styles of Distributed Computing

![alt text](assets/DistributedArchitectures.png)

## Inter-Process Communication (ICP) 

![alt text](assets/IPC.png)

It is a mechanism that allows two or more processes to communicate and exchange data with each other. In Distributed systems, processes may run on different computers. IPC allows them to exchange information through communication mechanisms such as message passing and remote procedure calls.  

IPC is required for the following reasons: 

1. Data sharing
2. Coordination
3. Resource sharing
4. Synchronization
5. Task collaboration

ICP is classified into two approaches:

### 1. Shared Memory
In shared Memory communication, multiple processes access a common memory region to exchange data. One process write data into the shared memory and another process reads it. 

### 2. Message Passing
Processes communicate by sending and receiving messages instead of directly accessing common memory. It is widely used in distributed systems because processes running on different computers cannot directly access each other's private memory.

Types: Synchronous and Asynchronous Messages.
