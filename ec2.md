# **What is Amazon EC2 and how does it work?**

## **I. 🧠 WHAT IS EC2?**

**EC2 (Elastic Compute Cloud)** is AWS's service for renting virtual servers (called EC2 Instances) on demand.

It is an example of **Infrastructure as a Service (IaaS)**.

Instead of purchasing and maintaining physical servers, you rent computing capacity from AWS.

**Example:** You need a Linux server to host a website. Launch an EC2 instance, install your application, and make it accessible over the internet.

## **II. 🎯 WHY DO WE NEED IT?**

EC2 solves the problem of owning and maintaining physical servers.

Without EC2:

- Buy physical hardware.
- Configure the operating system.
- Maintain the server.
- Upgrade hardware when demand increases.

With EC2:

- Rent computing power when needed.
- Choose CPU, RAM, storage and OS.
- Scale up or down based on demand.
- Pay based on usage and pricing model.

**Mental model:** EC2 = Renting a computer in AWS's data center.

## **III. 🏗️ WHERE DOES IT FIT?**

EC2 belongs to the **Compute** category.

```
AWS
 │
 ├── Storage     → S3, EBS, EFS
 ├── Compute     → EC2, Lambda
 ├── Database    → RDS, DynamoDB
 └── Networking  → VPC, ELB
```

EC2 is the virtual machine. Other services help it store data, handle traffic and scale.

### **EC2 ecosystem**

| Component                   | Purpose                                 |
| --------------------------- | --------------------------------------- |
| EC2 Instance                | Virtual server                          |
| EBS                         | Persistent block storage                |
| EFS                         | Shared file storage                     |
| Instance Store              | Temporary local storage                 |
| Security Group              | Virtual firewall                        |
| Elastic Load Balancer (ELB) | Distributes incoming traffic            |
| Auto Scaling Group (ASG)    | Automatically adjusts instance capacity |

## **IV. ⚙️ WHAT CAN YOU CONFIGURE IN AN EC2 INSTANCE?**

Think of launching an EC2 instance as configuring a computer before renting it.

| Configuration    | What it means        | Example               |
| ---------------- | -------------------- | --------------------- |
| Operating System | OS installed         | Linux, Windows, macOS |
| CPU              | Processing power     | 2 vCPUs               |
| RAM              | Working memory       | 8 GB                  |
| Storage          | Disk space           | 50 GB EBS             |
| Networking       | Network connectivity | Public/private IP     |
| Security Group   | Firewall rules       | Allow HTTP traffic    |
| User Data        | Startup automation   | Install web server    |

**Important terminology:**

- **AMI (Amazon Machine Image):** Template used to launch an EC2 instance, including its OS and initial software configuration.
- **Instance Type:** Defines the available compute resources, such as CPU and memory.

## **V. 🚀 WHAT IS EC2 USER DATA?**

**EC2 User Data = A startup script that automatically configures your instance when it launches.**

This is called *bootstrapping*.

Instead of manually installing software every time you launch a server, you provide instructions that execute automatically.

### **Example: Launch a website server**

Suppose you launch an Ubuntu EC2 instance.

You want it to automatically install a web server.

The process:

```
Launch EC2
    ↓
EC2 starts
    ↓
User Data script executes
    ↓
Install Apache
    ↓
Start Apache
    ↓
Website server is ready
```

Example tasks:

- Install software.
- Download application files.
- Install updates.
- Start services.
- Configure the environment.

### **Important things to remember**

1. By default, User Data scripts run during the initial launch, not every restart.
2. Linux User Data scripts run as the root user.
3. More commands mean longer startup time.
4. You can configure scripts to run on subsequent boots too.

**AWS documentation:** [EC2 User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html?utm_source=chatgpt.com).

## **VI. 🔗 IMPORTANT RELATIONSHIPS**

Understand how the EC2 ecosystem connects:

```
             EC2 Instance
                  |
       ┌──────────┼──────────┐
       |          |          |
      EBS      Security    IAM Role
    Storage     Group        |
       |          |          |
 Persistent   Firewall   AWS access
   storage     rules    permissions

       ELB → Distributes traffic
       ASG → Adjusts instance count
       EFS → Shared file storage
```

**Important distinction:** EC2, EBS, ELB, ASG and EFS are separate AWS services/features that work together in an architecture. They are not all components of one EC2 service.

## **VII. 🚫 ALTERNATIVES**

| Service           | When to use                                                     |
| ----------------- | --------------------------------------------------------------- |
| EC2               | Need control over a virtual server                              |
| Lambda            | Run code without managing servers                               |
| ECS / Fargate     | Run containerized applications                                  |
| Elastic Beanstalk | Deploy applications without managing all infrastructure details |

**The key difference:**

- EC2 → You manage the virtual server and much of its software environment.
- Lambda → AWS manages the underlying server infrastructure; you focus on code and execution.
- Fargate → AWS manages the underlying compute infrastructure for containers.

## **VIII. ⚠️ COMMON PROBLEMS**

| Problem                 | Likely cause           | First check      |
| ----------------------- | ---------------------- | ---------------- |
| Cannot connect to EC2   | Security Group         | Inbound rules    |
| Website not accessible  | Port blocked           | HTTP/HTTPS rules |
| EC2 cannot access S3    | IAM issue              | Instance Role    |
| User Data not executing | Script/configuration   | Startup logs     |
| Instance running slowly | Insufficient resources | CPU/RAM          |
| Data disappears         | Instance Store         | Storage type     |

## **IX. ⚖️ KEY TRADE-OFFS**

1. **Flexibility vs Management:** EC2 gives you control, but you manage the OS, updates and applications.
2. **Cost vs Capacity:** Larger instances provide more resources but generally cost more.
3. **Persistent vs Temporary Storage:** EBS is persistent storage; Instance Store is temporary and tied to the instance's lifecycle.

## **X. 🧑‍💻 ENGINEER MENTAL MODEL**

Think of EC2 as **renting a computer from AWS**.

You choose its CPU, RAM, OS, storage and networking. You can install anything you need and run applications on it.

As a Data Engineer, you might use EC2 to:

- Run a self-managed Spark cluster.
- Host data processing applications.
- Run custom Python scripts.
- Host services that interact with S3 or databases.

However, for managed Spark processing, you might choose EMR instead of managing everything yourself on EC2.

## **XI. 📝 MEMORY CARD**

**What:** EC2 = Virtual servers on AWS.

**Why:** Rent computing capacity without purchasing physical hardware.

**Use when:** You need control over a server, OS and application environment.

**Avoid when:** A fully managed or serverless service can do the job more efficiently.

**User Data:** Automates instance setup at launch.

**EBS:** Persistent block storage.

**Security Group:** Virtual firewall.

**ELB:** Distributes traffic.

**ASG:** Automatically adjusts instance capacity.

**Remember:** EC2 = Compute → Renting a configurable virtual computer.

**One thing to retain for your AWS Data Engineering journey:**

```
EC2      → Virtual server
S3       → Object storage
EBS      → Block storage
EFS      → Shared file storage
IAM Role → AWS permissions for EC2
SG       → Network firewall
User Data → Startup automation
```

These are foundational building blocks you'll repeatedly encounter when learning AWS architecture.

---------------

# **Can one EC2 instance have multiple types of storage, or do I need another EC2?**

**Yes! One EC2 instance can use multiple storage types simultaneously. You do NOT need another EC2 just because you need different types of storage.**

Think of EC2 as a computer and storage volumes as its disks.

## **1. Example**

Suppose you launch one EC2 instance:

```
             EC2 INSTANCE
                  |
       ┌──────────┼──────────┐
       |          |          |
      EBS       EBS       Instance
    Volume 1  Volume 2      Store
       |          |          |
       OS       Data       Temporary
    Software    Files      Storage
```

One EC2 instance can have multiple EBS volumes and can also use supported Instance Store storage.

## **2. Can I use different storage types together?**

| Storage        | Purpose                             | How EC2 uses it                       |
| -------------- | ----------------------------------- | ------------------------------------- |
| EBS            | Persistent block storage            | Attach as a disk                      |
| Instance Store | Temporary, high-speed local storage | Available on supported instance types |
| EFS            | Shared file storage                 | Mount over network                    |
| S3             | Object storage                      | Access through AWS APIs/SDK           |

## **3. When do I need another EC2?**

You need another EC2 when you need additional computing capacity or an independent server, NOT simply additional storage.

Examples:

- Need more CPU/RAM → Consider a larger EC2 or another instance.
- Need another operating system → Launch another EC2.
- Need additional disk space → Attach another EBS volume.
- Need shared files across multiple EC2 instances → Use EFS.
- Need to store large datasets → Use S3.

## **4. Important mental model**

```
EC2 = Compute (the computer)

EBS = Persistent disk attached to EC2

Instance Store = Temporary local disk

EFS = Shared network file system

S3 = Object storage accessed over network
```

**Remember:** Compute and storage are separate resources in AWS. You can scale storage independently of compute in many situations.

-----------------

# **What are the different EC2 Instance Types, and how do I choose between them?**

## **I. 🧠 WHAT ARE EC2 INSTANCE TYPES?**

EC2 Instance Types define the **hardware resources available to your virtual server**, primarily:

- CPU (processing power)
- RAM (memory)
- Storage performance
- Network bandwidth

Different applications need different hardware configurations. AWS provides different instance families optimized for different workloads.

**Mental model:** Choosing an EC2 instance is like choosing a computer based on what you want to run on it.

## **II. 🎯 THE 5 MAIN EC2 INSTANCE CATEGORIES**

| Instance category     | Optimized for                           | Typical use cases                            |
| --------------------- | --------------------------------------- | -------------------------------------------- |
| General Purpose       | Balanced CPU + RAM                      | Web servers, development environments        |
| Compute Optimized     | High CPU                                | Batch processing, HPC, media processing      |
| Memory Optimized      | High RAM                                | In-memory databases, caching, analytics      |
| Storage Optimized     | High storage performance                | NoSQL databases, data-intensive workloads    |
| Accelerated Computing | Specialized hardware (GPU/accelerators) | Machine learning, AI, graphics               |
| HPC Optimized         | High-performance computing              | Scientific simulations, complex computations |

### **1. General Purpose (T, M families)**

Balanced resources

- Balanced CPU, RAM and networking.
- Suitable for applications without one dominant resource requirement.

**Examples:**

- Hosting websites.
- Application servers.
- Development and testing environments.
- Small databases.

Example: `t3.micro`, `m7i.large`

### **2. Compute Optimized (C family)**

CPU intensive

- More processing power relative to memory.
- Suitable when CPU is the bottleneck.

**Examples:**

- Batch data processing.
- High-performance web servers.
- Media transcoding.
- Scientific computing.

Example: `c7i.large`

### **3. Memory Optimized (R, X, U families)**

RAM intensive

- Designed for workloads that need large amounts of RAM.
- Useful when data needs to be processed or retained in memory.

**Examples:**

- In-memory databases.
- Redis caching.
- Large relational databases.
- Real-time analytics.

Example: `r7i.large`

### **4. Storage Optimized (I, D, H families)**

High storage performance

- Designed for workloads requiring high local storage IOPS, throughput or low latency.
- Often use high-performance local NVMe storage.

**Examples:**

- NoSQL databases.
- Distributed file systems.
- Data-intensive workloads.
- High-frequency transactional workloads.

Example: `i4i.large`

### **5. Accelerated Computing (P, G, F, Inf, Trn families)**

- Uses specialized hardware such as GPUs and other accelerators.
- Designed for workloads that benefit from parallel processing or specialized hardware.

**Examples:**

- AI/ML model training.
- GPU-based inference.
- Graphics rendering.
- Specialized scientific workloads.

### **6. HPC Optimized (Hpc families)**

- Designed for high-performance computing.
- Focuses on high-speed networking, compute performance and large-scale parallel processing.

**Examples:**

- Weather simulations.
- Scientific research.
- Engineering simulations.

**Important:** HPC is sometimes presented separately in EC2 family classifications, but its central purpose is specialized high-performance computing.

## **III. 🔍 UNDERSTANDING EC2 NAMING CONVENTION**

Example: `m5.2xlarge`

Break it down:

```
m5.2xlarge
│ │  │
│ │  └── Instance size
│ └───── Generation
└─────── Instance family
```

| Part      | Meaning                |
| --------- | ---------------------- |
| `m`       | General Purpose family |
| `5`       | Fifth generation       |
| `2xlarge` | Instance size          |

The instance size determines how much CPU, RAM and other resources you receive.

For example:

- `m5.large`
- `m5.xlarge`
- `m5.2xlarge`
- `m5.4xlarge`

Generally, larger sizes provide more resources and cost more.

### **What about additional letters?**

Example: `c7gn.2xlarge`

- `c` → Compute optimized.
- `7` → Generation.
- `g` → AWS Graviton processor.
- `n` → Enhanced networking.
- `2xlarge` → Instance size.

You don't need to memorize every suffix. Just understand that AWS uses them to communicate instance characteristics.

Official reference: [EC2 Instance Naming Conventions](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com).

## **IV. 📍 HOW DO I CHOOSE AN INSTANCE TYPE?**

Think about the resource bottleneck.

| Your problem                    | Choose                    | Example    |
| ------------------------------- | ------------------------- | ---------- |
| Hosting a normal website        | General Purpose           | M family   |
| Small development server        | Burstable General Purpose | T family   |
| Heavy CPU-based processing      | Compute Optimized         | C family   |
| Large datasets processed in RAM | Memory Optimized          | R family   |
| Heavy local disk I/O            | Storage Optimized         | I family   |
| GPU-based ML training           | Accelerated Computing     | P family   |
| Large scientific simulations    | HPC Optimized             | Hpc family |

### **Data Engineering examples**

1. **Running a lightweight Python application** → T family → Low-cost burstable compute.
2. **Running CPU-intensive batch processing** → C family → More compute-focused resources.
3. **Processing large datasets in memory** → R family → More RAM.
4. **Running a database with intensive local disk operations** → I family → High local storage performance.

Important: For large-scale data engineering, you will also encounter EMR, Glue and Redshift. You don't necessarily need to run everything yourself on EC2.

## **V. ⚠️ IMPORTANT CONCEPT: BURSTABLE INSTANCES**

The T family deserves special attention.

Unlike typical fixed-performance instances, T instances provide a baseline CPU performance and can temporarily increase CPU usage using **CPU credits**.

Example:

- Your website normally uses 10% CPU.
- Occasionally, traffic increases and it needs 80% CPU.
- A burstable instance can temporarily handle that increase using accumulated CPU credits.

This makes T instances useful for workloads with low average CPU usage and occasional spikes.

**Remember:** T family = Burstable CPU performance.

## **VI. ⚖️ IMPORTANT TRADE-OFFS**

1. **More CPU doesn't mean more RAM.** Choose based on your workload.
2. **Newer generations can offer better price-performance**, but compare actual specifications and compatibility.
3. **Don't overprovision.** Paying for resources your application doesn't use wastes money.

## **VII. 🧑‍💻 ENGINEER MENTAL MODEL**

Think of EC2 instance selection like choosing a computer:

- General Purpose → Everyday laptop.
- Compute Optimized → Powerful processor.
- Memory Optimized → Large RAM capacity.
- Storage Optimized → High-performance disk.
- Accelerated Computing → GPU workstation.
- HPC Optimized → Specialized scientific computing machine.

**Your job as an engineer is to identify the workload's bottleneck and choose the appropriate instance family.**

## **VIII. 📝 MEMORY CARD**

**What:** EC2 instance types define the hardware resources of virtual servers.

**General Purpose:** Balanced CPU + RAM.

**Compute Optimized:** CPU-intensive workloads.

**Memory Optimized:** RAM-intensive workloads.

**Storage Optimized:** High local storage performance.

**Accelerated Computing:** GPU and specialized hardware.

**HPC:** Large-scale scientific computing.

**Naming:** `m5.2xlarge` = Family + Generation + Size.

**Remember:** Choose based on workload requirements, not simply the biggest instance.

### **Official AWS references**

1. [EC2 Instance Type Specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-type-specifications.html?utm_source=chatgpt.com)
2. [EC2 Naming Convention](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)
3. [EC2 Instance Types and Performance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html?utm_source=chatgpt.com)

**One correction to your course:** The T2 Micro example is an older-generation instance. T3 and T4g are also burstable general-purpose families. Always check current regional availability and pricing rather than assuming the course's examples are the latest.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EC2+1


----------------

