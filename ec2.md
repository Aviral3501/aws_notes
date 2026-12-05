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


# **What is the difference between Compute Optimized (C), Accelerated Computing (P/G), HPC Optimized, and Storage Optimized (I)?**

Your understanding is mostly correct. The important distinction is **what kind of resource is doing the heavy work**.

## **I. First, is OLTP suitable for Storage Optimized (I)?**

**Yes, but with an important distinction.**

OLTP (Online Transaction Processing) databases frequently perform reads and writes, so storage performance can become a bottleneck.

The I family is useful when your workload needs:

- High IOPS (input/output operations per second).
- Low storage latency.
- High local NVMe storage throughput.

However, **not every OLTP database needs an I-family instance**.

For example:

- Database bottleneck = disk I/O → Consider I family.
- Database bottleneck = RAM → Consider R family.
- Database bottleneck = CPU → Consider C family.

Also, EBS-backed database storage can be used with general-purpose or memory-optimized instances. You don't automatically need local NVMe storage.

## **II. The core difference between the four families**

Think of it this way:

| Family                           | What provides the processing power?              | Best suited for                  |
| -------------------------------- | ------------------------------------------------ | -------------------------------- |
| C – Compute Optimized            | Powerful CPUs                                    | CPU-intensive applications       |
| P/G – Accelerated Computing      | GPUs and specialized accelerators                | AI, ML, graphics                 |
| HPC – High Performance Computing | Specialized CPUs, GPUs and high-speed networking | Large-scale parallel simulations |
| I – Storage Optimized            | High-performance local storage                   | Storage-intensive workloads      |

## **III. Understand with practical examples**

### **1. Compute Optimized (C family)**

CPU-intensive

Uses powerful CPUs for general-purpose computation.

Examples:

- Heavy Python processing.
- CPU-intensive batch jobs.
- Data compression.
- High-performance web servers.

**Example:** You have 500 GB of data and need to perform CPU-intensive transformations. Your bottleneck is processing power, not memory or disk.

→ Choose C family.

### **2. Accelerated Computing (P/G families)**

GPU / Specialized hardware

Uses GPUs or other specialized accelerators to perform workloads that benefit from parallel processing.

Examples:

- Training deep learning models.
- LLM inference.
- GPU-based data processing.
- 3D graphics rendering.

**Example:** You want to train an LLM using millions of training examples.

A CPU can do this, but GPUs can perform many mathematical operations in parallel, making them much more suitable.

→ Consider P family.

For graphics-intensive workloads, G family is another example.

### **3. HPC Optimized (HPC family)**

Large-scale parallel computing

Designed for demanding scientific and engineering workloads.

Examples:

- Weather forecasting.
- Computational fluid dynamics.
- Molecular simulations.
- Large-scale engineering simulations.

**Example:** You want to simulate airflow around an aircraft.

The simulation is divided into many smaller computations that run across multiple compute nodes.

High-speed networking is particularly important because these nodes frequently exchange data.

→ Consider HPC instances.

**Important distinction:** HPC is not simply a more powerful C family. It is optimized for large-scale parallel computing, often involving specialized networking and tightly coordinated workloads.

### **4. Storage Optimized (I family)**

High storage I/O

Designed for workloads that need fast access to large amounts of locally stored data.

Examples:

- I/O-intensive databases.
- NoSQL databases.
- Distributed storage systems.
- Data-intensive applications.

**Example:** Your database performs thousands of disk operations per second, and storage latency is your bottleneck.

→ Consider I family.

## **IV. The most important distinction: C vs P vs HPC**

| Question                                      | Answer |
| --------------------------------------------- | ------ |
| Need more CPU processing?                     | C      |
| Need GPU acceleration for AI/ML?              | P      |
| Need GPU acceleration for graphics?           | G      |
| Need massive parallel scientific computation? | HPC    |
| Need high-speed local storage?                | I      |

One important clarification: **AI/LLM doesn't automatically mean P family, and simulations don't automatically mean HPC.**

- Traditional ML preprocessing can run on C.
- LLM inference may use P, depending on model size and throughput requirements.
- Small simulations may run on C.
- Large distributed simulations may benefit from HPC.

The workload's actual bottleneck determines the choice.

## **V. 🧠 Remember this mental model**

```
C   → CPU does the heavy work
P/G → GPU / accelerator does the heavy work
HPC → Multiple compute resources work together
I   → Storage does the heavy work
R   → Large RAM capacity is needed
M   → Balanced resources
T   → Burstable CPU performance
```

**My recommendation for remembering this for the AWS exam:** Don't memorize every instance family. Understand what resource each family optimizes and recognize the corresponding workload.

-------------------

# **What are EC2 Security Groups and how do they work?**

## **I. 🧠 WHAT IS A SECURITY GROUP?**

**Security Group = Virtual Firewall for your EC2 instance.**

It controls which network traffic can enter and leave your EC2 instance.

Example: Allow your computer to access an EC2 instance through SSH, but block everyone else.

## **II. 🎯 IMPORTANT CONCEPTS**

| Concept        | Simple explanation                             |
| -------------- | ---------------------------------------------- |
| Firewall       | Controls network traffic                       |
| Inbound Rules  | Traffic coming INTO EC2                        |
| Outbound Rules | Traffic going OUT of EC2                       |
| Allow Rules    | Security Groups only contain allow rules       |
| IP Address     | Identifies a device/network                    |
| IPv4           | Traditional IP format                          |
| IPv6           | Newer IP format with a larger address space    |
| Port           | Entry point for a particular network service   |
| Protocol       | Rules governing communication, e.g. TCP or UDP |
| Source         | Where inbound traffic is allowed to come from  |
| Destination    | Where outbound traffic is allowed to go        |
| CIDR           | Notation used to specify an IP address range   |
| `0.0.0.0/0`    | All IPv4 addresses                             |
| `::/0`         | All IPv6 addresses                             |

## **III. 🏗️ HOW DOES IT WORK?**

```
Your Computer
     |
     | Request on port 22
     ↓
Security Group
     |
     | Is this traffic allowed?
     ↓
EC2 Instance
```

- If allowed → Traffic reaches EC2.
- If blocked → Traffic is dropped.

**Default behaviour:**

| Direction | Default |
| --------- | ------- |
| Inbound   | Blocked |
| Outbound  | Allowed |

## **IV. 🔗 SECURITY GROUP RULES**

A security group rule typically contains:

| Field    | Meaning                                     |
| -------- | ------------------------------------------- |
| Type     | Purpose of traffic, e.g. SSH                |
| Protocol | TCP, UDP, etc.                              |
| Port     | Which port is allowed                       |
| Source   | Allowed incoming IP/range or security group |

Example:

```
Type: SSH
Protocol: TCP
Port: 22
Source: My IP
```

Meaning: Only traffic from your specified IP can access EC2 through SSH.

## **V. 🔗 SECURITY GROUP REFERENCES**

One security group can reference another security group instead of specifying IP addresses.

Example:

```
Load Balancer
     |
     | Security Group A
     ↓
EC2 Instance
     |
     | Security Group B
     ↓
Allows traffic from Group A
```

Why is this useful?

If EC2 instances change their IP addresses, you don't need to keep updating individual IP-based rules.

**Remember:** Security Group A can be allowed to communicate with instances associated with Security Group B.

## **VI. ⚙️ IMPORTANT CHARACTERISTICS**

1. **Multiple instances:** One security group can be attached to multiple EC2 instances.
2. **Multiple security groups:** One EC2 instance can have multiple security groups.
3. **Regional:** Security groups belong to a specific AWS Region and VPC.
4. **Outside EC2:** They operate at the network level, before traffic reaches the instance.
5. **Stateful:** If inbound traffic is allowed, its response traffic is automatically allowed, and vice versa.

## **VII. ⚠️ TROUBLESHOOTING**

| Error                 | Likely cause                                                                |
| --------------------- | --------------------------------------------------------------------------- |
| Connection timeout    | Security Group blocking traffic, or another network issue                   |
| Connection refused    | Traffic reached the server, but the application isn't accepting connections |
| Cannot SSH into Linux | Check port 22 and source IP                                                 |
| Cannot access website | Check port 80/443 and application status                                    |

**Important:** A timeout does not always mean a Security Group issue. Network ACLs, routing, and other network configurations can also block traffic.

## **VIII. 🔑 IMPORTANT PORTS FOR AWS CCP**

| Port | Protocol / Service | Purpose                       |
| ---- | ------------------ | ----------------------------- |
| 22   | SSH                | Connect to Linux EC2          |
| 21   | FTP                | File Transfer Protocol        |
| 22   | SFTP               | Secure File Transfer Protocol |
| 80   | HTTP               | Unencrypted website traffic   |
| 443  | HTTPS              | Encrypted website traffic     |
| 3389 | RDP                | Connect to Windows EC2        |

**Remember these three especially:**

- 22 → Linux SSH
- 80 → HTTP
- 443 → HTTPS
- 3389 → Windows RDP

## **IX. 🧑‍💻 ENGINEER MENTAL MODEL**

Think of a Security Group as a security guard outside your EC2 server.

- Inbound → Who can enter?
- Outbound → Where can my server communicate?
- Port → Which entrance is allowed?
- Protocol → What communication method?
- Source → Who is allowed to connect?

## **X. 📝 MEMORY CARD**

**What:** Virtual firewall for EC2.

**Inbound:** Traffic entering EC2.

**Outbound:** Traffic leaving EC2.

**Default:** All inbound blocked, all outbound allowed.

**Rules:** Allow rules only.

**Stateful:** Response traffic automatically allowed.

**Scope:** Region + VPC.

**Remember:** Security Group = Controls network access, not IAM permissions.

Official reference: [AWS Security Groups Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html?utm_source=chatgpt.com).

-----------------

# **Public IP vs Private IP vs Subnets vs IPv4 vs IPv6**

Let's understand the entire concept at a macro level, without getting into unnecessary networking details.

## **I. 🧠 WHAT IS AN IP ADDRESS?**

An **IP (Internet Protocol) address** is a logical address assigned to a network interface so that devices can identify where to send data.

Think of it like a postal address.

- Device = House
- IP address = Address of the house
- Network = Neighbourhood
- Router = Traffic controller that directs data between networks

**Why do we need it?**

When your laptop communicates with Google, the network needs to know where to send the request and where to return the response.

## **II. 🌐 PUBLIC IP**

A **Public IP** is an IP address that is globally routable over the internet.

It allows your network or device to communicate with external networks over the internet.

Example:

```
Your Laptop → Home Router → Internet → Google

Laptop:      192.168.1.10  (Private IP)
Home Router: 49.x.x.x      (Public IP)
```

**Why do we need Public IPs?**

Because devices outside your private network need a globally routable address to communicate with your network.

Examples:

- Hosting a publicly accessible website.
- Making an application accessible over the internet.
- Allowing external systems to connect to a server.

## **III. 🏠 PRIVATE IP**

A **Private IP** is an address used inside a private network, such as your home, office or AWS VPC.

Private IPs cannot be directly routed over the public internet.

There are three reserved IPv4 private address ranges:

| Range                         | Common usage              |
| ----------------------------- | ------------------------- |
| 10.0.0.0 – 10.255.255.255     | Large enterprise networks |
| 172.16.0.0 – 172.31.255.255   | Private networks          |
| 192.168.0.0 – 192.168.255.255 | Home networks             |

**Important concept: Private IPs can be reused.**

For example:

```
Your Home:
Laptop → 192.168.1.10

Company Network:
Laptop → 192.168.1.10

Another Company:
Laptop → 192.168.1.10
```

There is no conflict because these devices belong to different private networks.

They don't need globally unique addresses.

## **IV. 🤔 HOW DO WE SUPPORT BILLIONS OF DEVICES WITH LIMITED IPv4 ADDRESSES?**

This is where NAT comes into the picture.

IPv4 uses 32 bits, providing approximately **4.3 billion possible addresses**.

But there are billions of internet-connected devices.

How do we solve this?

**1. Private IP reuse**

Different organizations can reuse the same private IP ranges.

**2. NAT (Network Address Translation)**

Multiple devices inside a private network can share one public IPv4 address when accessing the internet.

Example:

```
Laptop  → 192.168.1.10
Mobile  → 192.168.1.11
TV      → 192.168.1.12
Tablet  → 192.168.1.13
              |
              v
           Router
              |
              v
       Public IP: 49.x.x.x
              |
              v
           Internet
```

The router translates private addresses into the public address and tracks connections so responses reach the correct device.

**The key difference:**

Private IP identifies devices within a private network. Public IP provides a globally routable address for internet communication.

A public IP does not necessarily identify one individual device. Multiple devices can share it.

## **V. 📦 WHAT IS A SUBNET?**

A **Subnet (Subnetwork)** is a smaller logical network created by dividing a larger network into smaller sections.

Imagine an enterprise has 1,000 devices.

Instead of putting everything into one network, it divides the network into smaller subnets.

Example:

```
Company Network: 10.0.0.0/16
          |
          |
     +----+----+
     |         |
     v         v
  Subnet A   Subnet B
  10.0.1.0/24  10.0.2.0/24
     |         |
     v         v
 Web Servers  Database Servers
```

**Why do we create subnets?**

- Organize devices into smaller networks.
- Separate application tiers.
- Control network traffic.
- Improve security and isolation.

### **How does this work in AWS?**

In AWS, you create a VPC (Virtual Private Cloud), which is your logically isolated network.

Inside that VPC, you create subnets.

```
AWS Region
    |
    v
VPC (Your private network)
    |
    +----------------------+
    |                      |
    v                      v
Public Subnet          Private Subnet
    |                      |
    v                      v
Web Server             Database
Load Balancer          Application Server
```

- VPC = Your AWS network.
- Public Subnet = Has a route to an Internet Gateway.
- Private Subnet = Does not have a direct route to an Internet Gateway.

**Remember:** A subnet is not automatically public just because an EC2 instance has a public IP. Its routing configuration also matters.

## **VI. 🔢 IPv4 VS IPv6**

These are two versions of the Internet Protocol.

| Feature              | IPv4           | IPv6                                          |
| -------------------- | -------------- | --------------------------------------------- |
| Address size         | 32 bits        | 128 bits                                      |
| Format               | `192.168.1.10` | `2001:db8::1`                                 |
| Address capacity     | \~4.3 billion  | \~3.4 × 10³⁸                                  |
| NAT                  | Commonly used  | Generally not needed for address conservation |
| Address availability | Limited        | Extremely large                               |

**Why was IPv6 introduced?**

IPv4 addresses were becoming insufficient as the number of internet-connected devices increased.

IPv6 provides an enormous address space, allowing devices and network interfaces to have globally unique addresses.

**Remember:**

- IPv4 → Limited addresses; private IPs and NAT help conserve public addresses.
- IPv6 → Vast address space; supports an enormous number of globally unique addresses.

## **VII. 🔗 HOW EVERYTHING CONNECTS**

Consider a typical enterprise network:

```
                  INTERNET
                      |
                      |
                  Public IP
                      |
                      v
               Router / Firewall
                      |
                      v
                PRIVATE NETWORK
                      |
               +------+------+
               |             |
               v             v
           SUBNET A       SUBNET B
               |             |
               v             v
          Web Servers    Database Servers
          10.0.1.10      10.0.2.10
```

When a user accesses a public website:

1. The request reaches the public-facing network address.
2. The router/firewall handles the incoming traffic.
3. Traffic is directed to the appropriate internal server.
4. The server processes the request and sends a response.

## **VIII. 📝 MEMORY CARD**

| Concept    | What to remember                                       |
| ---------- | ------------------------------------------------------ |
| IP Address | Logical address of a network interface                 |
| Public IP  | Globally routable internet address                     |
| Private IP | Internal network address                               |
| NAT        | Allows multiple private devices to share a public IPv4 |
| Subnet     | Smaller logical section of a network                   |
| IPv4       | 32-bit addressing                                      |
| IPv6       | 128-bit addressing                                     |
| VPC        | Your logically isolated AWS network                    |

**The most important mental model:**

- IP address → Identifies a network interface.
- Public IP → Enables globally routable communication.
- Private IP → Enables internal network communication.
- NAT → Helps conserve public IPv4 addresses.
- Subnet → Divides a network into smaller sections.
- IPv6 → Solves the address-space limitation of IPv4.

**One final clarification:** An IP address does not permanently identify a physical device. A device can have multiple IP addresses, and IP addresses can change over time.

---------------------


# **Why Are We Still Using IPv4 When IPv6 Exists?**

Your last assumption is actually quite close: **IPv4 still works well enough, and replacing it everywhere is a massive undertaking.**

But there are a few important reasons.

## **1. IPv4 + NAT solved the immediate problem**

Originally, IPv4 had approximately 4.3 billion possible addresses.

As internet usage grew, we started running out of publicly available IPv4 addresses.

Instead of immediately replacing IPv4, the industry adopted **NAT (Network Address Translation)**.

This allowed:

- Multiple devices to share one public IPv4 address.
- Organizations to reuse private IP ranges.
- Existing infrastructure to continue operating.

This significantly extended IPv4's usefulness.

**Important:** NAT didn't create more IPv4 addresses. It made existing public addresses go much further.

## **2. IPv6 requires an enormous infrastructure transition**

Think about how many systems currently depend on IPv4:

- Routers and networking equipment.
- Enterprise applications.
- Servers and data centers.
- Firewalls and security configurations.
- Internet service providers.
- Legacy software.

Moving everything to IPv6 requires upgrading, configuring and testing infrastructure.

Companies don't want to replace working systems unless there is a sufficient business or technical reason.

## **3. IPv4 and IPv6 can coexist**

This is particularly important.

We don't have to switch everything from IPv4 to IPv6 overnight.

There are three common approaches:

| Approach    | Meaning                                                       |
| ----------- | ------------------------------------------------------------- |
| Dual Stack  | A device/network supports both IPv4 and IPv6.                 |
| Tunneling   | IPv6 traffic travels through an IPv4 network (or vice versa). |
| Translation | Converts communication between IPv4 and IPv6.                 |

Dual Stack is particularly common during the transition.

## **4. Is IPv4 + NAT enough to support everyone forever?**

Not necessarily.

NAT helps conserve public IPv4 addresses, but it has limitations:

- Public IPv4 addresses remain scarce.
- NAT adds complexity to network communication.
- Some applications work better with end-to-end connectivity.
- Large networks need additional workarounds to manage address shortages.

IPv6 provides a much cleaner long-term solution to address exhaustion.

## **5. The actual mental model**

Think about it this way:

| Question                                 | Answer                                             |
| ---------------------------------------- | -------------------------------------------------- |
| Why was IPv6 created?                    | IPv4 address exhaustion.                           |
| Why does IPv4 still work?                | Private addressing + NAT extend its usefulness.    |
| Why not replace IPv4 immediately?        | Infrastructure, compatibility and migration costs. |
| Is IPv6 better for address availability? | Yes, overwhelmingly.                               |
| Will IPv4 disappear immediately?         | No, both will coexist during the transition.       |

**The key difference:**

IPv4 is not still used because it has enough addresses to give every device a unique public IP.

It is still used because NAT, private addressing and existing infrastructure make it practical and economically viable.

IPv6 is the long-term direction, but replacing a globally established networking system takes time.

**Engineer mental model:**

Don't think of IPv6 as a replacement that companies can simply turn on.

Think of it as a gradual migration of the entire internet's networking infrastructure.

--------------------

# AWS Security Groups, Firewalls & VPC Networking — Production-Level Mental Model

The best way to understand Security Groups is to imagine you're designing the network security of a real production application.

Let's use an **e-commerce application running entirely on AWS**.

You'll understand:

1. What Security Groups actually are.
2. How components communicate securely.
3. How multiple Security Groups work together.
4. Inbound vs outbound rules.
5. Stateful vs stateless firewalls.
6. Security Group vs Network ACL.
7. Common production scenarios and mistakes.

The most important thing to understand upfront:

**A Security Group is a virtual firewall attached to network interfaces (ENIs) that controls which network traffic is allowed in and out of AWS resources.**

It doesn't control what a user is allowed to do inside an application. It controls network-level communication.

---

## I. 🏗️ PRODUCTION SCENARIO: E-COMMERCE APPLICATION

Imagine you're building an e-commerce platform.

Your architecture looks like this:

```
                  INTERNET
                     |
                     |
               Application Users
                     |
                     v
              Application Load
                 Balancer
                     |
                     v
             Backend Application
                  (EC2)
                     |
          +----------+----------+
          |                     |
          v                     v
     Database                Redis Cache
     (RDS)                    (EC2)
          |
          v
      S3 Storage
```

Let's assume:

| Component     | Purpose                     | Network placement   |
| ------------- | --------------------------- | ------------------- |
| Load Balancer | Receives user requests      | Public subnets      |
| Backend EC2   | Processes application logic | Private subnets     |
| RDS           | Stores application data     | Private subnets     |
| Redis         | Caching                     | Private subnets     |
| S3            | Stores files/images         | AWS-managed service |

Now, here's the security problem.

Should every component be allowed to communicate with every other component?

**Absolutely not.**

For example:

- Internet users should access the application.
- Internet users should NOT directly access the database.
- Backend EC2 should access the database.
- Backend EC2 should access Redis.
- Redis should NOT accept connections from the internet.
- The load balancer should communicate with the backend.
- The database should NOT initiate arbitrary connections to the backend.

This is exactly where Security Groups come in.

---

## II. 🔐 HOW SECURITY GROUPS WORK

Think of each Security Group as a firewall policy assigned to an AWS resource's network interface.

For our architecture, we create four Security Groups:

| Security Group | Attached to   | Responsibility                      |
| -------------- | ------------- | ----------------------------------- |
| SG-ALB         | Load Balancer | Allow public web traffic            |
| SG-APP         | Backend EC2   | Allow traffic from ALB              |
| SG-DB          | RDS           | Allow database traffic from backend |
| SG-REDIS       | Redis EC2     | Allow Redis traffic from backend    |

The important idea:

**Different components can have different Security Groups because they have different communication requirements.**

### How the communication happens

```
Internet
   |
   | HTTPS (443)
   v
[ SG-ALB ]
   |
   | HTTP (8080)
   v
[ SG-APP ]
   |
   | PostgreSQL (5432)
   v
[ SG-DB ]

[ SG-APP ]
   |
   | Redis (6379)
   v
[ SG-REDIS ]
```

Each Security Group defines which traffic is allowed.

Notice that the database doesn't need to accept traffic from the internet or from the load balancer.

It only needs to accept traffic from the backend application.

## III. INBOUND VS OUTBOUND RULES

Every Security Group has two types of rules.

### 1. Inbound rules (Ingress)

Control what traffic is allowed to ENTER a resource.

Example: Your backend EC2 receives requests from the load balancer.

| Type       | Protocol | Port | Source |
| ---------- | -------- | ---- | ------ |
| Custom TCP | TCP      | 8080 | SG-ALB |

Meaning:

Only resources associated with SG-ALB can initiate connections to this backend on port 8080.

### 2. Outbound rules (Egress)

Control what traffic is allowed to LEAVE a resource.

Example: Your backend EC2 connects to PostgreSQL.

| Type       | Protocol | Port | Destination |
| ---------- | -------- | ---- | ----------- |
| PostgreSQL | TCP      | 5432 | SG-DB       |

Meaning:

The backend is allowed to initiate database connections to resources associated with SG-DB.

### Important default behaviour

| Rule     | New Security Group default |
| -------- | -------------------------- |
| Inbound  | Deny all                   |
| Outbound | Allow all                  |

You must explicitly add inbound rules. Outbound access is allowed by default, but you can restrict it.

---

## IV. THE MOST IMPORTANT CONCEPT: STATEFUL FIREWALL

This is something you absolutely need to understand.

AWS Security Groups are **stateful**.

What does that mean?

Imagine:

1. Your backend EC2 sends a request to the database.
2. The database receives the request.
3. The database sends a response.
4. The response is automatically allowed back through the Security Group because it belongs to an established connection.

You don't need to create a separate inbound rule for the response.

Example:

```
Backend EC2                 Database
     |                          |
     |------ Request ---------->|
     |                          |
     |<----- Response ----------|
     |                          |
       Automatically permitted
```

Even if the database Security Group doesn't explicitly allow outbound traffic on that response port, the response to an allowed connection is permitted.

The same applies in reverse: responses to allowed inbound connections can leave the resource.

**Remember:**

- Inbound request allowed → Response automatically allowed.
- Outbound request allowed → Response automatically allowed.

This is what makes Security Groups stateful.

---

## V. CAN MULTIPLE RESOURCES SHARE ONE SECURITY GROUP?

Yes. This is an important architectural decision.

Imagine you have three backend EC2 instances:

```
             SG-APP
                |
       +--------+--------+
       |        |        |
       v        v        v
     EC2-1    EC2-2    EC2-3
```

All three instances have the same Security Group.

This means they receive the same set of network access rules.

Why would you do this?

Because all three servers perform the same application role and have similar connectivity requirements.

For example:

- All three receive traffic from the load balancer.
- All three connect to the database.
- All three need the same application port.

Instead of configuring three separate firewalls, you reuse one Security Group.

**Important:** If you change SG-APP, the change applies to all associated resources.

### What if two resources have different requirements?

Use separate Security Groups.

For example:

```
EC2-APP-1 ── SG-APP
EC2-APP-2 ── SG-APP

EC2-ADMIN ── SG-ADMIN
```

The application servers and administrative server can have different network permissions.

This is the basic principle of network isolation.

---

## VI. CAN ONE RESOURCE HAVE MULTIPLE SECURITY GROUPS?

Yes. And this is different from sharing one Security Group across multiple resources.

Imagine one EC2 instance has two Security Groups:

```
             EC2 INSTANCE
                  |
          +-------+-------+
          |               |
          v               v
       SG-APP          SG-MONITORING
          |               |
          v               v
     App traffic      Monitoring traffic
```

The EC2 instance receives the combined permissions of both Security Groups.

For example:

**SG-APP**

| Direction | Port | Source |
| --------- | ---- | ------ |
| Inbound   | 8080 | SG-ALB |

**SG-MONITORING**

| Direction | Port | Source               |
| --------- | ---- | -------------------- |
| Inbound   | 9090 | SG-MONITORING-SERVER |

The instance can now receive:

- Application traffic on port 8080.
- Monitoring traffic on port 9090.

The rules are aggregated. They do not override or replace one another.

**Important:** Security Groups don't have priority or rule ordering. If any attached Security Group allows a connection, the Security Group layer allows it, subject to other network controls.

---

## VII. CAN TWO INSTANCES WITH THE SAME SECURITY GROUP COMMUNICATE?

This is a common source of confusion.

The answer is: **Only if the Security Group rules permit it.**

Having the same Security Group doesn't automatically mean every instance can communicate with every other instance.

Example:

```
              SG-APP
                 |
          +------+------+
          |             |
          v             v
        EC2-A          EC2-B
```

Suppose SG-APP has this inbound rule:

| Port | Source |
| ---- | ------ |
| 8080 | SG-ALB |

EC2-A cannot automatically connect to EC2-B on port 8080 because EC2-A isn't associated with SG-ALB.

If you want instances sharing SG-APP to communicate with each other, add:

| Port | Source |
| ---- | ------ |
| 8080 | SG-APP |

Now instances associated with SG-APP can initiate connections to one another on port 8080.

This is called **self-referencing a Security Group**.

---

## VIII. PRODUCTION SCENARIOS YOU SHOULD RECOGNIZE

Let's explore the practical situations you'll encounter as an AWS engineer.

### Scenario 1: Public website accessible to everyone

You have an EC2 instance hosting a public website.

You want users worldwide to access it.

**Security Group: SG-WEB**

| Direction | Protocol | Port | Source      |
| --------- | -------- | ---- | ----------- |
| Inbound   | TCP      | 80   | `0.0.0.0/0` |
| Inbound   | TCP      | 443  | `0.0.0.0/0` |

`0.0.0.0/0` means all IPv4 addresses.

If using IPv6, you may also need `::/0`.

Result:

- Anyone can access the website.
- Other ports remain blocked by this Security Group.
- SSH (22) isn't automatically accessible.

**Production consideration:** Publicly exposing SSH to everyone is generally a bad practice.

### Scenario 2: Only your company employees should access an EC2 instance

You have an EC2 instance used for internal administration.

You don't want the entire internet accessing it.

You can configure:

| Direction | Protocol | Port | Source            |
| --------- | -------- | ---- | ----------------- |
| Inbound   | TCP      | 22   | `203.0.113.10/32` |

This allows SSH only from that particular public IPv4 address.

`/32` means one specific IPv4 address.

For production, consider AWS Systems Manager Session Manager instead of exposing SSH to the internet.

### Scenario 3: Backend should communicate with the database, but nobody else should

This is one of the most important production patterns.

Architecture:

```
Internet
   |
   v
Load Balancer
   |
   v
Backend EC2
   |
   v
RDS Database
```

Security Groups:

**SG-ALB**

| Direction | Port | Source      |
| --------- | ---- | ----------- |
| Inbound   | 443  | `0.0.0.0/0` |

**SG-APP**

| Direction | Port | Source |
| --------- | ---- | ------ |
| Inbound   | 8080 | SG-ALB |

**SG-DB**

| Direction | Port | Source |
| --------- | ---- | ------ |
| Inbound   | 5432 | SG-APP |

What does this achieve?

- Internet users can reach the load balancer.
- Only the load balancer can reach the backend on port 8080.
- Only the backend can initiate PostgreSQL connections to the database.
- Internet users cannot directly access the database.

Notice something important:

We reference the Security Group itself rather than specifying individual EC2 private IP addresses.

Why?

Because backend instances can be replaced, scaled or assigned different private IPs.

The Security Group reference continues to identify the resources associated with that group.

This is one of the most useful AWS networking practices.

### Scenario 4: Backend needs Redis, but the database doesn't

Imagine:

- Backend needs PostgreSQL.
- Backend also needs Redis.
- Redis doesn't need database access.
- Database doesn't need Redis access.

Architecture:

```
             BACKEND
             /     \
            /       \
           v         v
       DATABASE    REDIS
```

Create:

| Security Group | Inbound rule         |
| -------------- | -------------------- |
| SG-DB          | TCP 5432 from SG-APP |
| SG-REDIS       | TCP 6379 from SG-APP |

Result:

- Backend → Database: Allowed.
- Backend → Redis: Allowed.
- Database → Redis: Not allowed by these rules.
- Redis → Database: Not allowed by these rules.

This is called **network segmentation**.

You only permit the communication that the application actually requires.

### Scenario 5: Application needs to download data from S3

Suppose your backend EC2 needs to download files from S3.

Does S3 need to be assigned a Security Group?

No.

S3 is an AWS-managed service, not an EC2 instance inside your VPC.

Your backend can communicate with S3 through:

- A NAT Gateway and internet routing, or
- An S3 VPC Gateway Endpoint.

The endpoint allows private connectivity to S3 without requiring internet access through a NAT Gateway.

You also need appropriate IAM permissions and, where applicable, bucket policies.

**Important distinction:**

Security Groups control network communication. IAM controls whether your application is authorized to perform operations such as reading an S3 object.

Network access does not automatically mean application-level permission.

### Scenario 6: Two applications need different levels of access

Imagine you have:

```
Application A → Production
Application B → Development
```

Both applications run inside the same VPC.

You don't necessarily want development resources accessing production databases.

Create separate Security Groups:

- SG-PROD-APP
- SG-PROD-DB
- SG-DEV-APP
- SG-DEV-DB

Allow only the required connections.

For example:

```
PROD-APP → PROD-DB    Allowed
DEV-APP  → DEV-DB     Allowed

PROD-APP → DEV-DB     Not allowed
DEV-APP  → PROD-DB    Not allowed
```

This is an example of isolating environments.

---

## IX. SECURITY GROUP VS NETWORK ACL (NACL)

AWS has another important network security mechanism called a Network Access Control List.

Both control network traffic, but they work differently.

| Feature         | Security Group                                | Network ACL                        |
| --------------- | --------------------------------------------- | ---------------------------------- |
| Applied at      | Resource/network interface level              | Subnet level                       |
| Stateful?       | Yes                                           | No (stateless)                     |
| Allow rules     | Yes                                           | Yes                                |
| Deny rules      | No                                            | Yes                                |
| Rule evaluation | All rules are considered together             | Rules evaluated in numerical order |
| Return traffic  | Automatically allowed for tracked connections | Must be explicitly allowed         |

### Example: Why does stateful vs stateless matter?

Suppose your EC2 instance receives an HTTP request.

With Security Groups:

```
Client → EC2: Request allowed
Client ← EC2: Response automatically allowed
```

With NACLs:

```
Client → EC2: Request allowed
Client ← EC2: Response must ALSO be allowed
```

NACLs may need explicit rules for return traffic, including the relevant ephemeral ports used by TCP connections.

### When should you use each?

- Security Groups → Primary resource-level network firewall.
- NACLs → Additional subnet-level network restrictions.

**The key difference:** Security Groups are stateful and resource-oriented. NACLs are stateless and subnet-oriented.

You can use both together for defence in depth.

---

## X. SECURITY GROUP VS ROUTE TABLE VS INTERNET GATEWAY

These three concepts are often confused.

They solve different problems.

| Component        | Main responsibility                                              |
| ---------------- | ---------------------------------------------------------------- |
| Route Table      | Determines where network traffic should go                       |
| Internet Gateway | Provides internet connectivity to a VPC                          |
| Security Group   | Determines which traffic is permitted                            |
| NAT Gateway      | Allows private subnet resources to initiate internet connections |

Example:

Your EC2 instance is in a public subnet.

For it to receive internet traffic, you generally need:

1. A public IP address.
2. A route from its subnet to an Internet Gateway.
3. Security Group rules permitting the required inbound traffic.
4. Any applicable NACL rules to permit the traffic.

Having a Security Group that permits HTTPS does not automatically make your EC2 instance publicly accessible.

**Remember:**

- Route Table → Where should traffic go?
- Internet Gateway → How can the VPC communicate with the internet?
- Security Group → Is this traffic allowed?
- NACL → Is this traffic permitted at the subnet boundary?

---

## XI. ⚠️ COMMON SECURITY GROUP MISTAKES

| Problem                                 | Likely cause                            | First check                      |
| --------------------------------------- | --------------------------------------- | -------------------------------- |
| EC2 inaccessible                        | Missing inbound rule                    | SSH/RDP port and source          |
| Backend cannot reach DB                 | DB SG doesn't allow backend             | SG reference and DB port         |
| Website inaccessible                    | Routing or SG issue                     | Public IP, route table, port 443 |
| One EC2 can communicate, another cannot | Different SG associations               | Attached SGs                     |
| Database exposed                        | Overly permissive inbound rule          | Remove public CIDR access        |
| Application cannot access internet      | Missing route/NAT or egress restriction | Route table and outbound rules   |
| Same SG instances cannot communicate    | No self-referencing inbound rule        | SG rules                         |
| S3 access denied                        | IAM or bucket policy                    | Application permissions          |

### Five rules to remember

1. Never expose database ports directly to the internet.
2. Prefer referencing Security Groups instead of hardcoding private IP addresses for application-to-application communication.
3. Keep inbound rules restrictive.
4. Restrict outbound rules where your security requirements justify it.
5. Separate Security Groups based on application roles and trust boundaries.

## XII. 🧑‍💻 ENGINEER MENTAL MODEL

When designing AWS networking, think in this order:

```
1. VPC
   Where does my application live?

2. Subnets
   How do I divide my network?

3. Route Tables
   Where should traffic travel?

4. Internet Gateway / NAT Gateway
   How does traffic reach external networks?

5. Security Groups
   Which resources can communicate?

6. Network ACLs
   What additional subnet-level restrictions apply?

7. IAM
   Is the application authorized to access AWS services?
```

### Important relationships

```
Internet
   |
   v
Internet Gateway
   |
   v
Public Subnet
   |
   v
Load Balancer (SG-ALB)
   |
   v
Private Subnet
   |
   v
Backend EC2 (SG-APP)
   |
   +----------+
   |          |
   v          v
  RDS       Redis
 (SG-DB)   (SG-REDIS)
```

One additional distinction: Security Groups are attached to network interfaces, and AWS resources such as EC2, RDS and load balancers use them through their network interfaces.

### XIII. 📝 MEMORY CARD

| Question                            | Answer                                      |
| ----------------------------------- | ------------------------------------------- |
| What is SG?                         | Virtual, stateful firewall                  |
| What does inbound control?          | Incoming connections                        |
| What does outbound control?         | Outgoing connections                        |
| Stateful means?                     | Response traffic is automatically permitted |
| Can multiple resources share SG?    | Yes                                         |
| Can one resource have multiple SGs? | Yes, permissions are combined               |
| Can SG block specific traffic?      | No explicit deny rules                      |
| Can SG reference another SG?        | Yes                                         |
| SG vs NACL?                         | Resource-level vs subnet-level              |
| SG vs IAM?                          | Network access vs AWS permissions           |

**The single most important thing to remember:**

A Security Group is not necessarily one firewall per EC2 instance. It is a reusable set of network access rules.

You can attach the same Security Group to multiple resources, attach multiple Security Groups to one resource, and reference other Security Groups to establish controlled communication between application components.

---

### Official AWS documentation

For future reference, these are the most useful resources:

1. Security Groups – AWS VPC Documentation
2. Security Group Rules and Behaviour
3. Security Group Referencing
4. Security Groups vs Network ACLs

My recommendation: Make sure you understand Sections IV, VI, VIII and IX particularly well. These cover statefulness, multiple Security Groups, production communication patterns and NACL differences. They form the foundation for understanding AWS networking in real projects.

-----------------------

# **AWS Dynamic IP Addresses, Service Discovery & CIDR Notation (/16, /24, /32)**

You're asking two very important questions that connect directly to how production AWS architectures work:

1. **If AWS resources are constantly created and terminated, how do other services know their new IP addresses?**
2. **What do&#x20;**`/8`**,&#x20;**`/16`**,&#x20;**`/24`**,&#x20;**`/32`**&#x20;actually mean when defining IP addresses and subnets?**

Let's understand both using one production example.

# **I. 🏗️ HOW DOES AWS HANDLE CHANGING IP ADDRESSES?**

First, your understanding is correct: in production, engineers generally avoid hardcoding individual EC2 private IP addresses into application configurations.

Instead, we use **stable references, DNS names, load balancers and service discovery**.

Consider this architecture:

```
             Users
               |
               v
        Load Balancer
               |
               v
        Backend Service
               |
        +------+------+
        |             |
        v             v
     EC2-1          EC2-2
     10.0.1.10      10.0.1.11
```

Now imagine EC2-1 terminates and AWS creates a replacement.

The new instance gets a different private IP:

```
Old EC2-1: 10.0.1.10 (Terminated)

New EC2-1: 10.0.1.25 (Created)
```

How does the rest of the application know about this?

## **1. Load Balancer: Automatically tracks backend instances**

This is one of the most common production patterns.

Instead of your application connecting directly to individual EC2 IP addresses, it connects to a Load Balancer.

```
             Backend Application
                      |
                      v
                Load Balancer
                      |
              +-------+-------+
              |               |
              v               v
            EC2-1           EC2-2
          10.0.1.10       10.0.1.11
```

When instances are created or terminated:

- Auto Scaling can register new instances with the target group.
- Terminated instances are deregistered.
- The load balancer distributes traffic across healthy registered targets.

You don't manually update IP addresses in your application.

**Mental model:** Your application knows the Load Balancer's DNS name. The Load Balancer manages the changing backend instances.

## **2. Security Groups: Reference other Security Groups, not individual IPs**

Remember our earlier example?

```
Backend EC2 → Database
```

Instead of configuring:

```
Allow 10.0.1.10
Allow 10.0.1.11
Allow 10.0.1.12
```

You configure:

```
Allow traffic from SG-APP
```

Now, whenever a new EC2 instance joins SG-APP, it is covered by the same Security Group-based access policy.

You don't need to update the database Security Group every time an application instance changes.

**Mental model:** Security Groups identify a group of network interfaces, not a hardcoded list of individual IP addresses.

## **3. DNS & Service Discovery: How services find each other**

Another important mechanism is **DNS (Domain Name System)**.

Instead of remembering an IP address, a service can communicate using a DNS name.

For example:

```
Database IP: 10.0.2.15

Instead of using:
10.0.2.15

Application uses:
database.company.internal
```

DNS resolves the name to the appropriate IP address.

If the underlying IP changes, the DNS record can be updated.

In AWS, commonly used solutions include:

| AWS service           | Responsibility                                   |
| --------------------- | ------------------------------------------------ |
| Route 53              | DNS name resolution                              |
| AWS Cloud Map         | Service discovery                                |
| Load Balancer DNS     | Stable entry point to changing backend instances |
| ECS Service Discovery | Helps services discover other ECS services       |

### **How this looks in a production application**

```
Order Service
     |
     | Uses DNS name
     v
payment.company.internal
     |
     v
DNS / Service Discovery
     |
     +------------------+
     |                  |
     v                  v
 Payment Instance 1   Payment Instance 2
 10.0.2.10            10.0.2.11
```

When instances change, service discovery or the associated load-balancing mechanism updates the available destinations.

The application continues using the service name.

**Important distinction:**

- Load Balancer → Distributes traffic across registered targets.
- DNS → Resolves names to network addresses.
- Service Discovery → Helps applications find available service instances.
- Security Group → Controls whether network communication is permitted.

These solve different problems.

## **4. How production AWS applications generally work**

You rarely manage every IP address manually.

A typical architecture looks like this:

```
Users
  |
  v
Route 53 (DNS)
  |
  v
Application Load Balancer
  |
  v
Target Group
  |
  +----------+----------+
  |          |          |
 EC2-1      EC2-2      EC2-3
  |          |          |
  +----------+----------+
             |
             v
         Database
```

The responsibilities are separated:

1. Route 53 provides DNS resolution.
2. The Load Balancer provides a stable entry point.
3. The Target Group tracks registered backend instances and their health.
4. Auto Scaling creates and terminates instances.
5. Security Groups control allowed communication.
6. Applications use DNS names or service endpoints instead of hardcoded IPs.

**One important caveat:** Not every AWS resource is automatically discoverable. The relevant service must be registered, configured or integrated with the discovery mechanism.

# **II. 🔢 UNDERSTANDING CIDR: WHAT DOES /8, /16, /24 MEAN?**

This is actually much simpler than it looks.

First, remember:

An IPv4 address contains **32 bits**.

Example:

```
192.168.1.10
```

It consists of four sections, each containing 8 bits.

```
192      .168      .1        .10
8 bits   8 bits    8 bits    8 bits

Total = 32 bits
```

Now, what does `/24` mean?

It means:

**The first 24 bits represent the network portion, and the remaining 8 bits represent the host portion.**

That's it.

## **1. Understand the basic relationship**

| CIDR  | Network bits | Host bits | Total possible addresses |
| ----- | ------------ | --------- | ------------------------ |
| `/8`  | 8            | 24        | 16,777,216               |
| `/16` | 16           | 16        | 65,536                   |
| `/24` | 24           | 8         | 256                      |
| `/28` | 28           | 4         | 16                       |
| `/32` | 32           | 0         | 1                        |

Notice the pattern:

- Bigger number after `/` → More bits reserved for the network.
- More network bits → Fewer host bits.
- Fewer host bits → Fewer available addresses.

**Visualise a /24 network**

# **24 bits**

Network

# **8**

Host bits

Blue = identifies the network. Green = identifies addresses within that network.

Total = 32 bits.

## **2. Let's take a real example: 192.168.1.0/24**

```
Network: 192.168.1.0/24

Range:
192.168.1.0
      to
192.168.1.255
```

There are 256 total addresses.

Why?

Because the last section has 8 bits.

\\[ 2^8 = 256 \\]

So you have 256 possible address combinations.

For a conventional IPv4 subnet, the first address is the network address and the last is the broadcast address.

That leaves 254 traditionally usable host addresses.

**AWS exception to remember:** AWS reserves five IPv4 addresses in every subnet, so a `/24` AWS subnet has 251 usable IPv4 addresses, not 254.

## **3. What does /16 look like?**

Consider:

```
10.0.0.0/16
```

The first 16 bits represent the network.

The remaining 16 bits represent addresses within that network.

\\[ 2^{16} = 65,536 \\]

The complete range is:

```
10.0.0.0
    to
10.0.255.255
```

Compare it with `/24`:

```
10.0.0.0/16
    |
    +-- 10.0.0.0/24
    |
    +-- 10.0.1.0/24
    |
    +-- 10.0.2.0/24
    |
    +-- ... many more subnets
```

This is an important AWS concept:

**A VPC gets a CIDR range, and you divide that range into smaller subnet CIDR ranges.**

For example:

```
VPC: 10.0.0.0/16
       |
       +-- Public Subnet A:  10.0.1.0/24
       |
       +-- Public Subnet B:  10.0.2.0/24
       |
       +-- Private Subnet A: 10.0.3.0/24
       |
       +-- Private Subnet B: 10.0.4.0/24
```

Each subnet gets its own non-overlapping address range within the VPC.

## **4. How do I calculate the number of IP addresses?**

Remember just one formula:

\\[ \text{Total IP addresses} = 2^{(32-\text{CIDR prefix})} \\]

Examples:

| CIDR  | Calculation  | Total addresses |
| ----- | ------------ | --------------- |
| `/8`  | \\(2^{24}\\) | 16,777,216      |
| `/16` | \\(2^{16}\\) | 65,536          |
| `/24` | \\(2^8\\)    | 256             |
| `/28` | \\(2^4\\)    | 16              |
| `/32` | \\(2^0\\)    | 1               |

### **One particularly important concept: /32**

Suppose you see this in a Security Group:

```
203.0.113.10/32
```

It means exactly one IPv4 address.

Compare:

```
203.0.113.10/32  → One IP address

203.0.113.0/24   → 256 IP addresses

10.0.0.0/16      → 65,536 IP addresses
```

This is why `/32` is commonly used when allowing access from one specific public IP address.

## **III. ⚠️ IMPORTANT AWS RULES TO AVOID MISTAKES**

1. **VPC CIDR:** Defines the overall IPv4 address space available to your VPC.
2. **Subnet CIDR:** Defines the address range available to that particular subnet.
3. **No overlapping subnets:** Subnet address ranges within a VPC must not overlap.
4. **AWS reserves five IPv4 addresses per subnet:** Always account for this when planning capacity.
5. `/32`**&#x20;means one IPv4 address:** Useful for restricting access to one IP.

One more practical detail: an EC2 instance's private IP generally survives stop/start, but is released when the instance is terminated. Its public IPv4 can change after a stop/start unless you use an Elastic IP.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Virtual Private Cloud+1



## **IV. 🧑‍💻 FINAL ENGINEER MENTAL MODEL**

When working with production AWS infrastructure, remember:

```
DYNAMIC RESOURCES
      |
      v
Load Balancer / DNS / Service Discovery
      |
      v
Finds the appropriate service instances

Security Groups
      |
      v
Controls which resources can communicate

CIDR
      |
      v
Defines the size and boundaries of IP ranges

VPC
      |
      v
Contains subnets

Subnets
      |
      v
Contain network interfaces and resources
```

### **What you should remember**

| Concept                  | Mental model                                                     |
| ------------------------ | ---------------------------------------------------------------- |
| Hardcoded IP             | Fragile when resources change                                    |
| Load Balancer            | Stable entry point for changing backend instances                |
| DNS                      | Converts names into IP addresses                                 |
| Service Discovery        | Helps services locate one another                                |
| Security Group reference | Allows communication based on network-interface group membership |
| `/16`                    | Larger network range                                             |
| `/24`                    | Smaller network range                                            |
| `/32`                    | Exactly one IPv4 address                                         |

**The biggest takeaway:**

In production, we generally identify services by stable names, service registrations, target groups or Security Group references rather than manually maintaining lists of changing IP addresses.

And when designing your AWS network, CIDR determines how much address space you allocate to your VPC and its subnets.

### **Official AWS documentation**

- [VPC IP Addressing and CIDR](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-ip-addressing.html?utm_source=chatgpt.com)
- [Subnet Sizing and Reserved IPs](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html?utm_source=chatgpt.com)
- [Security Group Referencing](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html?utm_source=chatgpt.com)
- [How Elastic Load Balancing Works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html?shortFooter=true\&utm_source=chatgpt.com)

-------------------------

# **AWS Security Groups & Important Ports — Key Notes**

## **I. 🧠 WHAT IS A SECURITY GROUP?**

- Virtual firewall attached to EC2 network interfaces.
- Controls **inbound (incoming)** and **outbound (outgoing)** traffic.
- Contains only **ALLOW rules**, no explicit DENY rules.
- Rules specify protocol, port and source/destination.
- Traffic blocked by SG never reaches the EC2 instance.

## **II. 🔐 DEFAULT BEHAVIOUR**

| Traffic  | Default   |
| -------- | --------- |
| Inbound  | Block ALL |
| Outbound | Allow ALL |

Security Groups are **stateful**:

- Allowed incoming request → Response automatically allowed.
- Allowed outgoing request → Response automatically allowed.

## **III. ⚙️ SECURITY GROUP RULE STRUCTURE**

| Field       | Meaning                          |
| ----------- | -------------------------------- |
| Type        | Traffic/service type             |
| Protocol    | TCP, UDP, etc.                   |
| Port        | Communication endpoint           |
| Source      | Where inbound traffic comes from |
| Destination | Where outbound traffic goes      |

Important CIDR values:

- `0.0.0.0/0` → All IPv4 addresses.
- `::/0` → All IPv6 addresses.
- `x.x.x.x/32` → Exactly one IPv4 address.

## **IV. 🔗 IMPORTANT SECURITY GROUP BEHAVIOURS**

1. **Multiple instances → One Security Group:** Same rules apply to all associated instances.
2. **One instance → Multiple Security Groups:** Permissions from all attached groups are combined.
3. **Security Group referencing:** One SG can allow traffic originating from another SG.
4. **Dynamic IPs:** SG references avoid maintaining individual instance IP addresses.
5. **Region/VPC scope:** Security Groups belong to a specific VPC within a specific AWS Region.
6. **Separate SSH Security Group:** Good practice to isolate administrative access from application access.

### **Example: Security Group referencing**

```
EC2-A (SG-1) ──────> EC2-B (SG-2)

EC2-B's inbound rule:
Allow traffic from SG-1

EC2-A can connect regardless of its private IP.
```

## **V. 🚨 TROUBLESHOOTING**

| Error              | Likely meaning                                                                    |
| ------------------ | --------------------------------------------------------------------------------- |
| Connection timeout | SG blocking traffic, or another network/routing issue                             |
| Connection refused | Traffic reached the destination, but application/port isn't accepting connections |
| Access denied      | Could be application-level or IAM permissions                                     |

**Remember:** A timeout is not always a Security Group issue. Also check routing, NACLs and connectivity.

## **VI. 🔢 IMPORTANT PORTS (REMEMBER THESE)**

| Port     | Protocol / Service | Purpose                       |
| -------- | ------------------ | ----------------------------- |
| **22**   | SSH                | Secure login to Linux EC2     |
| **21**   | FTP                | File Transfer Protocol        |
| **22**   | SFTP               | Secure File Transfer Protocol |
| **80**   | HTTP               | Unencrypted web traffic       |
| **443**  | HTTPS              | Encrypted web traffic         |
| **3389** | RDP                | Remote login to Windows EC2   |



Exam essential

&#x20;Memorize these six port numbers.



## **VII. 📝 MEMORY CARD**

- **Security Group:** Virtual firewall for network interfaces.
- **Inbound:** Controls incoming connections.
- **Outbound:** Controls outgoing connections.
- **Default:** Inbound blocked, outbound allowed.
- **Stateful:** Response traffic automatically permitted.
- **SG referencing:** Allows communication based on Security Group membership, not hardcoded IPs.
- **Multiple SGs:** Permissions are combined.
- **SSH:** 22 (Linux).
- **RDP:** 3389 (Windows).
- **HTTP/HTTPS:** 80/443.

**Senior Engineer takeaway:** Security Groups define which resources can communicate with each other, on which ports, and from which network sources. Prefer restrictive rules and Security Group references over hardcoded IP addresses.

---------------

# **AWS EC2 Connectivity, SSH, TCP, UDP & Network Protocols**

The objective is to understand how your computer communicates with an EC2 instance, why SSH exists, and how different networking protocols fit together.

## **I. 🧠 WHY DO WE NEED SSH?**

Imagine you launch an EC2 Linux instance on AWS.

The instance is running somewhere inside an AWS data center. You don't physically have access to its keyboard, monitor or operating system.

But you need to:

- Install software.
- Execute Linux commands.
- Configure applications.
- Check logs.
- Troubleshoot issues.
- Perform server maintenance.

**The problem:** How do you remotely control a computer without physically accessing it?

**The solution: Remote Access Protocols.**

SSH was developed to provide secure remote command-line access over an untrusted network.

It encrypts communication so that commands, credentials and responses aren't transmitted as readable plaintext.

```
Your Computer
     |
     | SSH connection
     | (Encrypted)
     v
Internet
     |
     v
AWS EC2 Instance
     |
     v
Linux Terminal
```

**Mental model:** SSH gives you a remote terminal to control a Linux server.

## **II. 🔌 WHAT IS A NETWORK PROTOCOL?**

A protocol is simply a set of rules that defines how two devices communicate.

Imagine two people communicating:

- They need a common language.
- They need rules for exchanging information.
- They need a way to understand whether messages arrived.

Computers need similar rules.

Different protocols solve different communication problems.

| Protocol | Purpose                                               |
| -------- | ----------------------------------------------------- |
| TCP      | Reliable, ordered data delivery                       |
| UDP      | Lightweight communication without guaranteed delivery |
| HTTP     | Web communication                                     |
| HTTPS    | Encrypted web communication                           |
| SSH      | Secure remote server access                           |
| FTP      | File transfer                                         |
| SFTP     | Secure file transfer                                  |

## **III. TCP VS UDP**

These are two fundamental transport-layer protocols.

**TCP (Transmission Control Protocol)**

TCP was designed for reliable communication.

It establishes a connection and ensures data is delivered in order, with mechanisms for detecting loss and retransmitting missing data.

Example:

```
Computer A                 Computer B
    |                           |
    |------ Connection -------->|
    |------ Data -------------->|
    |<----- Acknowledgement ----|
    |------ More Data --------->|
```

Used for:

- SSH
- HTTP/HTTPS
- Database connections
- File transfers

**UDP (User Datagram Protocol)**

UDP sends data without establishing a connection or guaranteeing delivery and ordering.

It is useful when speed and low overhead matter more than retransmitting every lost packet.

Used for:

- DNS queries (commonly)
- Live streaming
- Online gaming
- Voice/video communication

**The key difference:**

- TCP → Reliability and ordered delivery.
- UDP → Lower overhead, no delivery guarantee.

## **IV. 🔐 WHAT EXACTLY IS SSH?**

SSH stands for **Secure Shell**.

It is an application-layer protocol that typically uses TCP port 22.

It allows you to securely access and control a remote machine.

How it works:

```
Your Laptop                     AWS EC2
    |                               |
    |------- SSH Request ---------->|
    |                               |
    |<------ Authentication --------|
    |                               |
    |------- Linux Commands ------->|
    |<------ Command Output --------|
```

SSH uses encryption and authentication to protect the session.

For AWS EC2, you commonly authenticate using an SSH key pair:

- Public key → Configured on the EC2 instance.
- Private key → Kept securely on your computer.

The private key proves that you are authorized to connect.

**Remember:** SSH is not an operating system or a terminal. It is a protocol for securely communicating with a remote machine.

## **V. 🖥️ WAYS TO CONNECT TO EC2**

The course introduces three approaches.

| Method               | What it does                                                |
| -------------------- | ----------------------------------------------------------- |
| SSH                  | Connects through a command-line terminal                    |
| PuTTY                | Windows SSH client                                          |
| EC2 Instance Connect | Connects through a browser or supported SSH-based workflows |

The underlying purpose is the same: establish a remote connection to your EC2 instance.

### **How does EC2 Instance Connect work?**

Instead of opening your own terminal and manually managing the SSH connection, you can use the AWS Console.

AWS provides a browser-based connection experience for supported instances.

Important: EC2 Instance Connect still uses SSH underneath. It doesn't replace the SSH protocol.

## **VI. 🌐 HOW DO PORTS FIT INTO THIS?**

An IP address identifies the network interface you want to communicate with.

A port identifies the particular application or service you want to reach on that interface.

Think:

```
IP Address = Which server?
Port       = Which service on that server?
Protocol   = What communication rules?
```

Important ports:

| Port | Protocol | Purpose               |
| ---- | -------- | --------------------- |
| 22   | SSH      | Remote Linux access   |
| 21   | FTP      | File transfer         |
| 80   | HTTP     | Web traffic           |
| 443  | HTTPS    | Secure web traffic    |
| 3389 | RDP      | Remote Windows access |

Example:

```
EC2 Public IP:  15.x.x.x

15.x.x.x:22   → SSH
15.x.x.x:80   → HTTP
15.x.x.x:443  → HTTPS
```

Security Groups determine which of these connections are allowed.

## **VII. 🔗 PUTTING EVERYTHING TOGETHER**

When you connect to an EC2 Linux instance:

```
YOUR COMPUTER
      |
      v
SSH Client
      |
      v
TCP Protocol
      |
      v
Port 22
      |
      v
AWS Security Group
      |
      v
EC2 Network Interface
      |
      v
Linux SSH Server
      |
      v
Authentication
      |
      v
REMOTE LINUX TERMINAL
```

Each component has a separate responsibility:

| Component      | Responsibility                               |
| -------------- | -------------------------------------------- |
| IP address     | Identifies the destination network interface |
| TCP            | Provides reliable communication              |
| SSH            | Provides secure remote access                |
| Port 22        | Identifies the SSH service                   |
| Security Group | Allows or blocks network traffic             |
| SSH key        | Authenticates your identity                  |
| Linux shell    | Executes your commands                       |

## **VIII. 📝 MEMORY CARD**

- **SSH:** Secure remote access to Linux servers.
- **TCP:** Reliable, ordered communication.
- **UDP:** Lightweight communication without delivery guarantees.
- **HTTP:** Web communication.
- **HTTPS:** Encrypted web communication.
- **Port 22:** SSH.
- **Port 3389:** Windows Remote Desktop.
- **PuTTY:** SSH client commonly used on Windows.
- **EC2 Instance Connect:** Browser-based way to establish SSH connections.
- **SSH Key Pair:** Public key on server, private key kept by client.

**Final mental model:**

When you SSH into EC2, your computer uses an SSH client to establish an encrypted connection over TCP port 22. The Security Group must allow the connection, AWS must have a valid network path to the instance, and authentication must succeed before you can execute commands on the remote Linux machine.


---------------

# **IAM Roles for EC2 Instances**

## **I. 🧠 What is happening?**

An **IAM Role attached to an EC2 instance** gives applications and commands running inside that instance permission to access AWS services.

Instead of storing AWS access keys on the EC2 instance, AWS provides temporary credentials automatically through the attached role.

**Example:** An EC2 instance needs to list IAM users. Attach a role with `IAMReadOnlyAccess`, and the AWS CLI can perform that action without manually configuring credentials.

## **II. 🎯 Why do we need IAM Roles?**

The AWS CLI needs two things to perform an AWS operation:

1. **Credentials:** Who is making the request?
2. **Permissions:** What is that identity allowed to do?

Initially, the instructor ran:

```
aws iam list-users
```

It failed because the EC2 instance had no AWS credentials.

Running `aws configure` would ask for:

- Access Key ID
- Secret Access Key
- Default Region

But storing personal IAM access keys on EC2 is dangerous. Anyone who gains access to the instance may be able to retrieve those credentials and misuse them.

**Better approach: Attach an IAM Role to EC2.**

## **III. 🏗️ How does it work internally?**

Understand this flow:

```
EC2 Instance
     |
     v
IAM Role attached
     |
     v
EC2 Instance Metadata Service (IMDS)
     |
     v
Temporary AWS Credentials
     |
     v
AWS CLI / Application
     |
     v
AWS Service (IAM, S3, Glue, etc.)
```

1. You create an IAM Role and attach permission policies.
2. You attach the role to your EC2 instance.
3. EC2 makes temporary credentials available through its **Instance Metadata Service (IMDS)**.
4. AWS CLI and AWS SDK automatically retrieve these credentials.
5. AWS checks the role's permissions before allowing the requested operation.

You don't manually retrieve or configure the credentials. AWS handles this automatically. Credentials are also rotated before they expire.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Identity and Access Management+1



## **IV. 📍 Practical example from the video**

The instructor created:

- **Role:** `DemoRoleForEC2`
- **Policy:** `IAMReadOnlyAccess`

Then attached the role to EC2.

| Action                                  | Result                  | Reason                                       |
| --------------------------------------- | ----------------------- | -------------------------------------------- |
| Run `aws iam list-users` without a role | Fails                   | No AWS credentials                           |
| Attach `DemoRoleForEC2`                 | Works                   | Role provides credentials and permissions    |
| Remove `IAMReadOnlyAccess`              | Access denied           | Credentials exist, but permission is missing |
| Attach the policy again                 | Works after propagation | Permission restored                          |

**Important distinction:**

- No credentials → AWS cannot authenticate the request.
- Credentials but no permission → AWS authenticates the request but denies the action.

This is the difference between **authentication and authorization**.

## **V. 🔗 Important relationships**

| Component         | Responsibility                                             |
| ----------------- | ---------------------------------------------------------- |
| IAM Role          | Identity assumed by EC2                                    |
| Trust Policy      | Defines who can assume the role (here, EC2)                |
| Permission Policy | Defines what the role can access                           |
| Instance Profile  | Container through which the role is attached to EC2        |
| IMDS              | Makes temporary role credentials available to the instance |
| AWS CLI           | Automatically uses those credentials                       |

One useful distinction: the EC2 console generally manages the instance profile for you. You don't need to manage it manually when attaching a role through the console.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Identity and Access Management+1



## **VI. ⚠️ Common problems**

| Problem                                     | Likely cause                                              |
| ------------------------------------------- | --------------------------------------------------------- |
| Unable to locate credentials                | No role attached or credentials unavailable               |
| Access denied                               | Role lacks required permission                            |
| Role attached but command fails             | Trust policy, permission policy, or resource policy issue |
| Permission change not immediately reflected | IAM changes may take time to propagate                    |

## **VII. 🧑‍💻 Engineer mental model**

Imagine an EC2 instance running a Python data pipeline that reads files from S3 and writes processed data to another S3 bucket.

Instead of storing AWS access keys inside your Python script:

```
EC2
  ↓
IAM Role
  ↓
Temporary Credentials
  ↓
Python / AWS SDK
  ↓
S3
```

Give the role only the required S3 permissions.

**The key principle: Applications running on AWS compute services should use IAM Roles rather than hardcoded, long-term access keys.**

This applies beyond EC2 too: Lambda functions, ECS tasks and other AWS compute workloads have their own role-based access patterns.

## **VIII. 📝 Memory Card**

- **What:** IAM Role gives EC2 an AWS identity.
- **Why:** Securely access AWS services without storing long-term credentials.
- **How:** Role → IMDS → temporary credentials → AWS API calls.
- **Use when:** EC2 applications need S3, Glue, IAM or other AWS access.
- **Remember:** Credentials establish identity; policies determine permissions.

**Official AWS documentation:** [IAM Roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html?utm_source=chatgpt.com) · [AWS guidance on access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/securing_access-keys.html?utm_source=chatgpt.com)

--------------

# **Correct Way to Provide AWS Access to EC2 Instances**



Best Practice

**Always use IAM Roles instead of hardcoding IAM Access Keys.**



```
EC2 Instance
     ↓
Attach IAM Role
     ↓
Role contains required Permission Policies
     ↓
AWS provides Temporary Credentials automatically
     ↓
AWS CLI / SDK uses those credentials
     ↓
Access AWS services securely
```

### **Correct approach**

1. Create an **IAM Role** trusted by EC2.
2. Attach only the necessary permission policies (Least Privilege).
3. Attach the IAM Role to your EC2 instance.
4. Run AWS CLI commands or applications without manually configuring credentials.
5. AWS automatically provides and rotates temporary credentials.

### **Never do this**

```
aws configure
```

Do not enter personal IAM Access Key IDs or Secret Access Keys directly into EC2, application code, scripts, or configuration files.

### **Example**

An EC2 instance needs to read files from S3.

- Create an IAM Role for EC2.
- Grant it only the required S3 read permissions.
- Attach the role to EC2.
- Your Python application or AWS CLI can now access permitted S3 resources.

**Remember this rule:**

> EC2 needs AWS access → IAM Role.\
> Application needs AWS access → Use the role provided by its AWS compute environment.\
> Never hardcode long-term AWS credentials.

This is a fundamental AWS security best practice.

---------------------

# **EC2 Instance Purchasing Options**

**Core idea:** AWS offers different EC2 purchasing options to balance **cost, flexibility, availability, and hardware control**. Choose based on how long your workload runs and whether it can tolerate interruption.

## **I. 🧠 The 6 purchasing options**

| Option                      | What it means                                                                                 | Best suited for                                          |
| --------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **On-Demand**               | Pay for compute as you use it. No long-term commitment.                                       | Short, unpredictable workloads                           |
| **Reserved Instances (RI)** | Commit to specific usage attributes for 1 or 3 years for a discount.                          | Long-running, predictable workloads                      |
| **Savings Plans**           | Commit to a fixed hourly spend ($/hour) for 1 or 3 years.                                     | Long-running workloads needing more flexibility          |
| **Spot Instances**          | Use spare AWS capacity at a large discount, but AWS can interrupt it.                         | Fault-tolerant, flexible workloads                       |
| **Dedicated Hosts**         | Reserve an entire physical server for your use.                                               | Compliance and server-bound software licensing           |
| **Dedicated Instances**     | Run instances on hardware dedicated to your account, without control over physical placement. | Workloads requiring dedicated hardware                   |
| **Capacity Reservations**   | Reserve EC2 capacity in a specific Availability Zone.                                         | Workloads that must be able to launch in a particular AZ |

## **II. 🎯 Understand each option**

### **1. On-Demand**

- No upfront payment or long-term commitment.
- Pay for what you use.
- Generally the most expensive option per unit of compute.
- Good when workload duration or demand is unpredictable.

**Example:** Temporarily launch an EC2 instance to test an application.

### **2. Reserved Instances**

- Commit for **1 or 3 years**.
- Discount in exchange for predictable, long-term usage.
- Standard RI: less flexibility in changing its attributes.
- Convertible RI: allows changes to attributes such as instance family, OS, tenancy and scope, subject to AWS exchange rules.
- Payment options: All Upfront, Partial Upfront, or No Upfront.
- Regional or zonal scope:
  - Regional: pricing benefit across the Region; no specific AZ capacity reservation.
  - Zonal: reserves capacity in a specific AZ.

**Example:** A database server expected to run continuously for years.

### **3. Savings Plans**

- Commit to a specific **hourly spend**, not a specific instance size.
- Commit for 1 or 3 years.
- Usage beyond your commitment is charged at On-Demand rates.
- More flexible than Reserved Instances, depending on the Savings Plan type.

**Example:** Commit to $10/hour of eligible compute usage while changing instance sizes as needed.

### **4. Spot Instances**

- Use spare AWS EC2 capacity at potentially very large discounts.
- AWS can interrupt your instance when capacity is needed back or other Spot conditions apply.
- Suitable for workloads that can handle interruptions.

**Examples:**

- Batch processing
- Data analysis
- Image processing
- Distributed workloads

**Avoid:** Critical workloads that cannot tolerate interruption, or databases requiring continuous availability.

### **5. Dedicated Hosts**

- You get an entire physical server dedicated to your use.
- Provides visibility and control over instance placement on the host.
- Useful for compliance requirements and eligible existing server-bound software licences.
- Available On-Demand or with reservations.

**Example:** A company needs to use existing software licences based on physical CPU sockets or cores.

### **6. Dedicated Instances**

- Instances run on hardware dedicated to your account.
- You do not control placement at the physical server level.
- Other instances from your own account may share the hardware.
- You do not get the same physical-server visibility and control as Dedicated Hosts.

### **7. Capacity Reservations**

- Reserve capacity in a **specific Availability Zone**.
- No fixed duration commitment; you can modify or cancel the reservation.
- No discount: charged at On-Demand rates, even if you don't launch an instance.
- Can be combined with eligible Regional Reserved Instances or Savings Plans for billing discounts.

**Example:** Your application must launch an EC2 instance in a particular AZ, and you need capacity assurance.

## **III. ⚖️ Most important differences**

These are the distinctions you should remember:

| Comparison                                | Key difference                                                                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Reserved Instance vs Savings Plan         | RI commits to an instance configuration; Savings Plan commits to hourly spending.                                              |
| Standard RI vs Convertible RI             | Standard offers greater discounts but less flexibility; Convertible allows eligible configuration exchanges for less discount. |
| Spot vs On-Demand                         | Spot is cheaper but interruptible; On-Demand is not subject to Spot interruptions.                                             |
| Dedicated Host vs Dedicated Instance      | Host gives control and visibility over the physical server; Dedicated Instance does not.                                       |
| Reserved Instance vs Capacity Reservation | RI primarily provides a billing discount; Capacity Reservation guarantees capacity in a specific AZ.                           |

**Important Savings Plans distinction:**

There are two types:

- **EC2 Instance Savings Plans:** Commit to an instance family in a Region. Flexible across sizes, OS and tenancy.
- **Compute Savings Plans:** More flexible across instance families, Regions, OS and tenancy; also apply to eligible Fargate and Lambda usage.

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Savings Plans+2

## **IV. 🏗️ How to choose: Practical decision guide**

| Your requirement                                        | Choose               |
| ------------------------------------------------------- | -------------------- |
| Unpredictable workload, no commitment                   | On-Demand            |
| Stable EC2 usage for 1–3 years                          | Reserved Instance    |
| Stable compute spending, but need flexibility           | Savings Plan         |
| Cheapest compute, workload can be interrupted           | Spot                 |
| Need an entire physical server / server-bound licensing | Dedicated Host       |
| Need single-tenant hardware without host-level control  | Dedicated Instance   |
| Must guarantee capacity in a particular AZ              | Capacity Reservation |

## **V. ⚠️ Important points and corrections**

1\. **Discount percentages are not fixed.** The instructor's figures (72%, 66%, 90%, etc.) are examples. Actual discounts depend on the purchasing option, configuration and current pricing.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Savings Plans+1



2\. **Reserved Instances cost money even if you don't use them.** You commit for the entire term.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud



3\. **Capacity Reservations are not discounts.** You pay On-Demand rates even when reserved capacity is unused.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud



4\. **Spot interruption is not only about price.** AWS can reclaim capacity when needed. AWS generally provides a two-minute interruption notice.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud+1



5\. **Reserved Instance Marketplace:** Standard Reserved Instances can be sold through the AWS Reserved Instance Marketplace, subject to its requirements.

6\. **On-Demand billing:** Current AWS billing has a 60-second minimum for running On-Demand instances, followed by per-second billing where supported. The exact billing rules depend on the platform.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud



## **VI. 🧑‍💻 Engineer mental model**

Think of EC2 purchasing as answering three separate questions:

```
1. How do I want to pay?
   On-Demand / Reserved / Savings Plans / Spot

2. Do I need guaranteed capacity?
   Capacity Reservation

3. Do I need dedicated physical hardware?
   Dedicated Host / Dedicated Instance
```

**One important architectural lesson:** These options aren't always mutually exclusive. For example, you can combine a Capacity Reservation with an eligible Savings Plan to get both capacity assurance and a billing discount.

## **VII. 📝 Memory Card**

- **On-Demand:** Pay as you go.
- **Reserved:** Commit to configuration for a discount.
- **Savings Plans:** Commit to hourly spending for a discount.
- **Spot:** Cheapest option, but interruptible.
- **Dedicated Host:** Entire physical server.
- **Dedicated Instance:** Hardware dedicated to your account.
- **Capacity Reservation:** Guaranteed EC2 capacity in a specific AZ, not a discount.

**For Data Engineering, especially remember Spot:** It can reduce the cost of fault-tolerant batch processing, distributed data processing and workloads that can resume after interruption.


---------------