# **Elastic Load Balancing and Auto Scaling Groups – Scalability, Elasticity & High Availability**

## **I. 🧠 WHAT IS SCALABILITY?**

**Scalability** is the ability of an application to handle increasing workloads by increasing its computing capacity.

In AWS, there are two types of scalability:

1. **Vertical Scalability (Scaling Up/Down)**
2. **Horizontal Scalability (Scaling Out/In)**

The instructor uses a call center example to explain these concepts.

## **II. 📈 TYPES OF SCALABILITY**

### **1. Vertical Scalability (Scaling Up / Down)**

**Concept:** Increase or decrease the size (computing power) of an existing machine.

**Call center example:**

- Junior operator → Senior operator.
- A senior operator can handle more calls because they have greater capacity/experience.
- Instead of hiring another operator, we upgrade the existing operator.

**AWS example:**

```
Before: EC2 t2.micro
       ↓ Upgrade
After:  EC2 t2.large
```

We increase the instance size, giving the application more computing resources.

**Where is it commonly used?**

- Non-distributed systems.
- Databases that need more processing power, memory or performance.

**Limitations:**

- There is a hardware limit to how much a machine can be upgraded.
- Beyond that limit, vertical scaling cannot provide additional capacity.
- Modern hardware limits can be very high, but they still exist.

### **2. Horizontal Scalability (Scaling Out / In)**

**Concept:** Increase or decrease the number of machines running an application instead of increasing the capacity of one machine.

**Call center example:**

```
1 operator
    ↓
2 operators
    ↓
3 operators
    ↓
...
6 operators
```

Each additional operator can independently handle calls.

**AWS example:**

```
1 EC2 instance
       ↓
2 EC2 instances
       ↓
3 EC2 instances
       ↓
6 EC2 instances
```

Instead of upgrading one EC2 instance, we add more EC2 instances.

**Important requirement:**

Horizontal scaling generally requires a **distributed system**.

Why?

- Work must be distributed across multiple instances.
- Instances must be capable of handling separate portions of the workload.
- The application must be designed to work across multiple machines.

**Where is it commonly used?**

- Web applications.
- Modern applications.
- Distributed application architectures.

**AWS services involved:**

- Amazon EC2 → Provides computing instances.
- Auto Scaling Groups (ASG) → Automatically adjust the number of EC2 instances.
- Elastic Load Balancing (ELB) → Distributes incoming traffic across instances.

## **III. 🏗️ HIGH AVAILABILITY (HA)**

**High Availability** means designing an application to remain operational even when an infrastructure component or location becomes unavailable.

In AWS, the instructor introduces High Availability using multiple Availability Zones (AZs).

**Call center example:**

```
         Incoming Calls
                |
         ---------------
         |             |
      New York     San Francisco
      Call Center  Call Center
         |             |
       Active        Active
```

Imagine:

- New York call center experiences a power outage.
- New York becomes unavailable.
- San Francisco continues handling calls.
- The organization can still provide its service.

San Francisco becomes busier, but the overall service survives the failure.

**AWS equivalent:**

```
              Application
                   |
          -------------------
          |                 |
         AZ-A              AZ-B
          |                 |
        EC2               EC2
       Instances         Instances
```

**Why use multiple AZs?**

- Survive the loss of an Availability Zone.
- Reduce the risk of application downtime.
- Maintain service availability during infrastructure failures.

**Important:**

- High Availability is about surviving failures.
- The goal is generally to survive a data center/Availability Zone disruption.
- Possible disruptions include power outages, earthquakes and other infrastructure disasters.

**AWS services involved:**

- Auto Scaling Group configured across multiple AZs.
- Load Balancer operating across multiple AZs.

## **IV. 🔄 SCALING UP, DOWN, OUT AND IN**

These four terms are important for understanding AWS architecture.

| Term         | Meaning                 | Example             |
| ------------ | ----------------------- | ------------------- |
| Scaling Up   | Increase instance size  | t2.micro → t2.large |
| Scaling Down | Decrease instance size  | t2.large → t2.micro |
| Scaling Out  | Increase instance count | 2 EC2 → 5 EC2       |
| Scaling In   | Decrease instance count | 5 EC2 → 2 EC2       |

### **Vertical scaling range mentioned by the instructor**

The instructor gives these examples to demonstrate the range of EC2 instance capacities:

| Instance      | RAM     | vCPU |
| ------------- | ------- | ---- |
| t2.nano       | 0.5 GB  | 1    |
| u-12tb1.metal | 12.3 TB | 448  |

These are lecture examples, not a complete or current list of EC2 instance types. Instance specifications can change over time.

### **Which AWS services handle these operations?**

```
Vertical Scaling
      |
Change EC2 instance size
      |
Scale Up / Scale Down


Horizontal Scaling
      |
Auto Scaling Group
      |
Scale Out / Scale In
      |
Load Balancer distributes traffic
```

**Key distinction:**

- Vertical scaling → Change the capacity of an instance.
- Horizontal scaling → Change the number of instances.

## **V. ☁️ SCALABILITY vs ELASTICITY vs AGILITY**

This is particularly important for AWS certification exams.

### **1. Scalability**

**Definition:** Ability of a system to accommodate a larger workload by increasing its computing capacity.

Can be achieved through:

- Scaling Up → Stronger hardware.
- Scaling Out → More machines/nodes.

Example: Your application receives more traffic, so you increase its EC2 capacity.

### **2. Elasticity**

**Definition:** Ability of a scalable system to automatically adjust its computing capacity according to the workload.

It is a more cloud-native concept.

**How it works:**

```
Low Traffic
     |
Fewer EC2 Instances
     |
Traffic Increases
     |
Automatically Add EC2 Instances
     |
Traffic Decreases
     |
Automatically Remove EC2 Instances
```

**Why is it important?**

- Matches computing capacity with actual demand.
- Automatically handles workload fluctuations.
- Avoids paying for unnecessary EC2 instances.
- Optimizes infrastructure costs through pay-per-use.

**Important distinction:**

Scalability means your system CAN handle more workload.

Elasticity means your system can automatically adjust capacity as workload changes.

### **3. Agility**

**Definition:** Ability of an organization to provision IT resources quickly, reducing the time required to make resources available to developers.

Example:

```
Traditional IT:
Request infrastructure → Wait weeks → Start development

AWS Cloud:
Request infrastructure → Available in minutes
```

**Benefits:**

- Faster development.
- Faster experimentation.
- Quicker deployment.
- Faster iteration and innovation.

**Important:** Agility is NOT a type of scalability or elasticity.

It is about how quickly an organization can obtain and use IT resources.

### **Exam Comparison**

| Concept     | What it means                                 | Key idea                     |
| ----------- | --------------------------------------------- | ---------------------------- |
| Scalability | Handle increasing workload                    | Increase capacity            |
| Elasticity  | Automatically adjust capacity based on demand | Match supply with demand     |
| Agility     | Provision resources quickly                   | Speed of obtaining resources |

## **VI. 🔗 IMPORTANT RELATIONSHIPS**

### **How EC2, Auto Scaling Groups and Load Balancers work together**

These three concepts are central to this section.

```
                Users
                  |
                  v
          Load Balancer (ELB)
                  |
          Distributes Traffic
                  |
          -------------------
          |        |        |
         EC2      EC2      EC2
          |        |        |
          -------------------
                  |
          Auto Scaling Group
                  |
       Monitors / Adjusts Capacity
                  |
          Add or Remove EC2
```

**Responsibilities:**

| Service                | Responsibility                                |
| ---------------------- | --------------------------------------------- |
| EC2                    | Runs the application                          |
| Auto Scaling Group     | Controls the number of EC2 instances          |
| Elastic Load Balancing | Distributes incoming traffic across instances |

### **How they support High Availability**

```
                   Users
                     |
               Load Balancer
                     |
             -----------------
             |               |
            AZ-A            AZ-B
             |               |
          EC2 x 2         EC2 x 2
             |               |
             -----------------
                     |
              Auto Scaling Group
```

If AZ-A becomes unavailable:

1. Instances in AZ-A become unavailable.
2. The application can continue serving traffic through AZ-B.
3. Auto Scaling can launch replacement instances in an unaffected AZ.
4. The load balancer routes traffic to healthy registered targets.

AWS documentation confirms that Auto Scaling Groups can distribute instances across multiple AZs and automatically launch replacements when an AZ becomes unavailable.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EC2 Auto Scaling+1



**Important relationship:**

- Auto Scaling Group → Maintains and adjusts computing capacity.
- Load Balancer → Distributes traffic.
- Multiple AZs → Protect against location-level infrastructure failures.

## **VII. ⚠️ IMPORTANT DISTINCTIONS & EXAM TRAPS**

| Question clue                                                      | Correct concept    |
| ------------------------------------------------------------------ | ------------------ |
| Increase the size of an EC2 instance                               | Vertical Scaling   |
| Increase the number of EC2 instances                               | Horizontal Scaling |
| Decrease the size of an EC2 instance                               | Scale Down         |
| Decrease the number of EC2 instances                               | Scale In           |
| Automatically add/remove instances based on demand                 | Elasticity         |
| Distribute application instances across multiple AZs               | High Availability  |
| Survive an AZ failure                                              | High Availability  |
| Make resources available to developers in minutes instead of weeks | Agility            |

**Important technical clarification:**

High Availability is not exclusively defined as running in two AZs. Multiple AZs are a common AWS architecture pattern for achieving it. HA also depends on application design, health checks, traffic routing and sufficient remaining capacity.

Also, simply deploying instances in multiple AZs does not guarantee that the application will survive a failure if its database or another critical dependency remains in a single AZ.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EC2 Auto Scaling+1



## **VIII. ⚖️ KEY TRADE-OFFS**

| Approach           | Advantage                                                | Limitation                                             |
| ------------------ | -------------------------------------------------------- | ------------------------------------------------------ |
| Vertical Scaling   | Simple; useful for databases and non-distributed systems | Hardware limits                                        |
| Horizontal Scaling | More capacity and distributed workload                   | Requires distributed architecture                      |
| High Availability  | Survives infrastructure failures                         | Additional infrastructure and potential cross-AZ costs |
| Elasticity         | Optimizes capacity and costs                             | Requires appropriate scaling configuration             |

## **IX. 🧑‍💻 ENGINEER MENTAL MODEL**

Think about these concepts as solving three different problems:

```
SCALABILITY
    |
    | Can my application handle more workload?
    |
    +---- Vertical → Bigger machine
    |
    +---- Horizontal → More machines


ELASTICITY
    |
    | Can capacity automatically adjust
    | when workload increases or decreases?
    |
    +---- Auto Scaling


HIGH AVAILABILITY
    |
    | Can my application survive
    | infrastructure failures?
    |
    +---- Multiple Availability Zones
    +---- Load Balancer
    +---- Auto Scaling Group


AGILITY
    |
    | How quickly can I obtain IT resources?
    |
    +---- Weeks → Minutes
```

**Senior Data Engineer perspective:**

For modern distributed applications, horizontal scaling is particularly important because you can add more compute instances instead of depending on one increasingly powerful machine.

However, scaling and availability solve different problems:

- Scaling → Handle workload.
- Availability → Survive failures.
- Elasticity → Adjust capacity automatically.
- Agility → Provision resources quickly.

## **X. 📝 MEMORY CARD**

| Question                            | Remember                                      |
| ----------------------------------- | --------------------------------------------- |
| What is scalability?                | Ability to handle increasing workloads        |
| Vertical scaling?                   | Increase/decrease machine size                |
| Horizontal scaling?                 | Increase/decrease machine count               |
| What is elasticity?                 | Automatically adjust capacity based on demand |
| What is High Availability?          | Keep services operational despite failures    |
| How to achieve HA in EC2?           | Multiple AZs + ASG + Load Balancer            |
| What is agility?                    | Provision IT resources quickly                |
| Which service manages EC2 capacity? | Auto Scaling Group                            |
| Which service distributes traffic?  | Elastic Load Balancing                        |

### **Official AWS Documentation**

- [What is Amazon EC2 Auto Scaling?](https://docs.aws.amazon.com/autoscaling/ec2/userguide/?utm_source=chatgpt.com)
- [Resilience in Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/disaster-recovery-resiliency.html?utm_source=chatgpt.com)
- [How Elastic Load Balancing Works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html?utm_source=chatgpt.com)

**Final takeaway:** Scalability makes your application capable of handling more workload. Elasticity automatically adjusts that capacity. High Availability ensures your application can continue operating when infrastructure fails. Agility makes obtaining the required infrastructure faster.

-------------------

# **Elastic Load Balancing (ELB) – Types, Architecture, Benefits & Differences**

## **I. 🧠 WHAT IS ELASTIC LOAD BALANCING?**

**Elastic Load Balancing (ELB)** is an AWS-managed service that automatically distributes incoming application traffic across multiple downstream targets, such as EC2 instances.

These downstream servers are also called **backend instances**.

### **Basic Architecture**

```
              Internet Users
              /     |     \
             /      |      \
            v       v       v
          ---------------------
          |   Load Balancer   |
          |        ELB        |
          ---------------------
             /      |      \
            v       v       v
          EC2      EC2      EC2
          #1       #2       #3
          |        |        |
          -------------------
             Backend Servers
```

### **How does it work?**

Imagine three EC2 instances running the same web application.

1. User 1 sends a request to the load balancer.
2. The load balancer forwards the request to EC2 instance 1.
3. EC2 instance 1 processes the request and returns a response.
4. User 2 sends another request, which can be forwarded to EC2 instance 2.
5. User 3 sends another request, which can be forwarded to EC2 instance 3.
6. As more users arrive, the load balancer distributes traffic across the available backend instances.

**Important:** The load balancer provides a single entry point for users, while multiple EC2 instances handle the actual application workload.

## **II. 🎯 WHY DO WE USE ELASTIC LOAD BALANCING?**

The instructor highlights five major benefits.

### **1. Distribute incoming traffic**

- Spreads incoming requests across multiple backend instances.
- Prevents one EC2 instance from handling all application traffic.
- Helps applications handle more users and workloads.

### **2. Single point of access**

- Users access the application through one DNS hostname.
- Users don't need to know the individual EC2 instance addresses.
- Backend instances can change without requiring users to know about those changes.

```
Users
  |
  v
Application DNS Hostname
  |
  v
Load Balancer
  |
  +---- EC2 #1
  +---- EC2 #2
  +---- EC2 #3
```

### **3. Handle backend instance failures**

ELB performs regular health checks on registered targets.

- If an EC2 instance becomes unhealthy, the load balancer stops routing normal traffic to it.
- Healthy instances continue receiving traffic.
- This hides individual backend failures from users, provided sufficient healthy capacity remains.

**Example:**

```
          Load Balancer
                |
       ---------------------
       |         |         |
      EC2       EC2       EC2
     Healthy   Failed    Healthy
       |         X         |
       |         |         |
       +----     X     ----+

Traffic goes only to healthy instances.
```

### **4. SSL/TLS termination (HTTPS)**

ELB can handle HTTPS connections on behalf of backend applications.

- Users establish secure HTTPS connections with the load balancer.
- The load balancer handles SSL/TLS termination.
- This reduces the need to configure HTTPS handling individually on every backend instance.

The load balancer can then communicate with backend instances using HTTP or HTTPS, depending on its configuration.

### **5. High Availability across multiple AZs**

- ELB can distribute traffic across multiple Availability Zones.
- If one AZ experiences an infrastructure failure, healthy targets in other AZs can continue handling requests.
- This helps achieve High Availability.

## **III. ⚙️ ELB IS A MANAGED AWS SERVICE**

ELB is managed by AWS.

This means you don't need to provision and maintain your own EC2 instances to run the load balancer.

**AWS manages:**

- Underlying load-balancing infrastructure.
- Infrastructure upgrades.
- Maintenance.
- High availability of the load-balancing service.

**You manage:**

- Load balancer configuration.
- Listeners and routing rules.
- Target groups and registered targets.
- Health check configuration.
- Security and access configuration.

### **Why not build your own load balancer on EC2?**

You could install and operate your own load-balancing software on EC2.

However, you would then need to handle:

- Provisioning the EC2 instances.
- Operating system maintenance.
- Software upgrades.
- Load balancer integration.
- Infrastructure availability.
- Scaling and operational maintenance.

**Key difference:**

```
Self-managed Load Balancer:
You manage the EC2 infrastructure + software.

AWS ELB:
AWS manages the load-balancing infrastructure.
You configure its behaviour.
```

ELB is generally the simpler operational choice because AWS handles the underlying infrastructure.

## **IV. 🏗️ FOUR TYPES OF AWS LOAD BALANCERS**

The instructor introduces four types:

1. Application Load Balancer (ALB)
2. Network Load Balancer (NLB)
3. Gateway Load Balancer (GWLB)
4. Classic Load Balancer (CLB)

IMPORTANT EXAM COMPARISON

| Load Balancer | OSI Layer   | Main Protocol / Technology | Primary Use                                |
| ------------- | ----------- | -------------------------- | ------------------------------------------ |
| ALB           | Layer 7     | HTTP, HTTPS, gRPC          | Application/web traffic                    |
| NLB           | Layer 4     | TCP, UDP, TLS              | Ultra-high-performance networking          |
| GWLB          | Layer 3     | GENEVE                     | Traffic inspection and security appliances |
| CLB           | Layer 4 & 7 | Older-generation protocols | Legacy applications                        |

**The key difference is the type of traffic each load balancer understands and handles.**

## **V. 🔍 APPLICATION LOAD BALANCER (ALB)**

Layer 7

**Purpose:** Distributes HTTP/HTTPS and other supported application-level traffic.

### **Important characteristics**

- Operates at Layer 7 (Application Layer).
- Supports HTTP and HTTPS.
- Supports gRPC.
- Provides HTTP routing features.
- Supports routing based on application-level information, such as URL paths and hostnames.
- Provides a DNS hostname as the application entry point.

### **Architecture**

```
             Users
               |
          HTTP / HTTPS
               |
               v
       -----------------
       |      ALB      |
       -----------------
          /    |    \
         v     v     v
        EC2   EC2   EC2
         #1    #2    #3
```

### **When do you use ALB?**

| Requirement           | Choose |
| --------------------- | ------ |
| HTTP web application  | ALB    |
| HTTPS web application | ALB    |
| gRPC application      | ALB    |
| Path-based routing    | ALB    |
| Host-based routing    | ALB    |

**Example:**

```
example.com/users  → Users Service
example.com/orders → Orders Service
```

An ALB can route requests to different target groups based on HTTP routing rules.

**Remember:** HTTP, HTTPS, gRPC and application-level routing are strong ALB exam clues.

## **VI. 🔍 NETWORK LOAD BALANCER (NLB)**

Layer 4

**Purpose:** Distributes network traffic at the transport layer, especially when extremely high performance and low-latency networking are required.

### **Important characteristics**

- Operates at Layer 4 (Transport Layer).
- Supports TCP and UDP.
- Also supports TLS.
- Designed for ultra-high performance.
- Can handle millions of requests per second.
- Supports static IP addresses.
- Supports Elastic IP addresses.

### **Static IP vs Static DNS**

This is an important distinction from ALB.

**ALB:**

- Provides a DNS hostname.
- Its underlying IP addresses can change.
- You generally use its DNS name to access it.

**NLB:**

- Provides static IP addresses.
- You can associate an Elastic IP with each enabled Availability Zone.
- Useful when clients require fixed IP addresses for allowlisting or network integration.

Remember:

```
ALB → DNS hostname
NLB → Static IP address (Elastic IP supported)
```

### **Architecture**

```
               Users
                  |
             TCP / UDP
                  |
                  v
          -----------------
          |      NLB      |
          -----------------
                  |
          -----------------
          |       |       |
          v       v       v
         EC2     EC2     EC2
          #1      #2      #3
```

The architecture is similar to ALB, but the important difference is the network layer at which traffic is handled.

### **When do you use NLB?**

| Requirement                     | Choose |
| ------------------------------- | ------ |
| TCP-based application           | NLB    |
| UDP-based application           | NLB    |
| TLS listener at network level   | NLB    |
| Millions of requests per second | NLB    |
| Static IP requirement           | NLB    |

**Exam keywords:**

- Layer 4
- TCP / UDP
- Ultra-high performance
- Millions of requests per second
- Static IP
- Elastic IP

## **VII. 🔍 GATEWAY LOAD BALANCER (GWLB)**

Layer 3

**Purpose:** Distributes network traffic across third-party security virtual appliances running on EC2 instances.

This is different from ALB and NLB.

ALB and NLB distribute traffic to application backend servers.

GWLB distributes traffic to security appliances that inspect or process network traffic.

### **Important characteristics**

- Operates at Layer 3 (Network Layer).
- Uses the GENEVE protocol.
- Uses IP packets as the traffic being inspected.
- Distributes traffic across virtual appliances.
- Helps deploy and scale security appliances.
- Supports use cases such as:
  - Firewalls.
  - Intrusion Detection Systems (IDS).
  - Intrusion Prevention Systems (IPS).
  - Deep Packet Inspection (DPI).

### **What are security virtual appliances?**

These are specialized software-based networking/security solutions running on EC2 instances.

For example:

- A firewall inspects traffic and applies security rules.
- An intrusion detection system identifies suspicious network activity.
- A deep packet inspection system examines packet contents.

Instead of managing a single security appliance, GWLB distributes traffic across multiple appliances.

### **Architecture and traffic flow**

This is the most important part of understanding GWLB.

```
                 Incoming Traffic
                        |
                        v
              -------------------
              | Gateway Load    |
              | Balancer (GWLB) |
              -------------------
                        |
                        v
             ----------------------
             | Security Appliances|
             | Running on EC2     |
             ----------------------
                  /         \
                 v           v
              EC2 FW #1    EC2 FW #2
                 \           /
                  \         /
                   ----------
                        |
                  Inspected Traffic
                        |
                        v
              -------------------
              | Gateway Load    |
              | Balancer (GWLB) |
              -------------------
                        |
                        v
                  Application
```

### **Step-by-step workflow**

1. Incoming network traffic reaches the Gateway Load Balancer.
2. GWLB selects a security appliance from its target group.
3. Traffic is forwarded to that appliance using GENEVE encapsulation.
4. The security appliance analyzes the traffic.
5. The appliance performs firewall, intrusion detection or deep packet inspection operations.
6. The processed traffic is sent back through the GWLB.
7. GWLB forwards the traffic towards the intended application.

The GWLB therefore sits in the network traffic path to facilitate inspection.

**Important distinction:**

GWLB does not primarily balance application requests across application servers.

It balances traffic across security appliances so that network inspection and security operations can scale.

### **What is GENEVE?**

GENEVE is the encapsulation protocol used between GWLB and its registered appliances.

The original IP packets are encapsulated with a GENEVE header and forwarded to the appliances.

For AWS GWLB:

- Operates at Layer 3.
- Uses GENEVE.
- Uses port 6081 for GENEVE traffic.

### **When do you use GWLB?**

| Requirement                                          | Choose |
| ---------------------------------------------------- | ------ |
| Distribute traffic across firewalls                  | GWLB   |
| Intrusion detection/prevention                       | GWLB   |
| Deep packet inspection                               | GWLB   |
| Scale third-party security appliances                | GWLB   |
| Inspect network traffic before reaching applications | GWLB   |

**Exam keywords:**

- Layer 3
- GENEVE
- Firewalls
- IDS / IPS
- Deep Packet Inspection
- Security virtual appliances
- EC2-based security appliances

## **VIII. 🔍 CLASSIC LOAD BALANCER (CLB)**

Previous generation

**Purpose:** Older-generation AWS load balancer.

### **Important characteristics**

- Supports Layer 4 and Layer 7.
- Layer 4 → TCP.
- Layer 7 → HTTP / HTTPS.
- Older generation of Elastic Load Balancing.
- Replaced by newer-generation ALB and NLB for most modern use cases.

### **Replacements**

```
Classic Load Balancer
        |
        +---- Application Load Balancer
        |          |
        |          +---- Layer 7
        |          +---- HTTP / HTTPS
        |
        +---- Network Load Balancer
                   |
                   +---- Layer 4
                   +---- TCP / UDP / TLS
```

**Instructor's exam guidance:**

The instructor says CLB was being retired in 2023 and suggests it would not appear in the exam.

**Technical correction (current AWS documentation):**

AWS still documents and supports Classic Load Balancers as a previous-generation service. AWS recommends migrating to a current-generation load balancer. Therefore, do not treat CLB as completely retired or unavailable. Know what it is, but prioritize ALB, NLB and GWLB for modern architecture decisions.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Elastic Load Balancing+2



## **IX. ⚖️ COMPLETE LOAD BALANCER COMPARISON**

This is the most important revision table for the AWS exam.

| Feature        | ALB                   | NLB                                   | GWLB                              | CLB                   |
| -------------- | --------------------- | ------------------------------------- | --------------------------------- | --------------------- |
| Full name      | Application LB        | Network LB                            | Gateway LB                        | Classic LB            |
| OSI Layer      | Layer 7               | Layer 4                               | Layer 3                           | Layer 4 & 7           |
| Main protocols | HTTP, HTTPS, gRPC     | TCP, UDP, TLS                         | GENEVE                            | TCP, SSL, HTTP, HTTPS |
| Main purpose   | Application routing   | High-performance networking           | Security inspection               | Legacy load balancing |
| Static IP      | No fixed IP guarantee | Yes                                   | Yes                               | No                    |
| DNS hostname   | Yes                   | Yes                                   | Yes                               | Yes                   |
| Main use case  | Web applications      | High-performance network applications | Firewalls and security appliances | Legacy applications   |

Sources: Official AWS documentation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Elastic Load Balancing+3



### **The three load balancers you must distinguish**

```
HTTP / HTTPS / gRPC
        |
        v
       ALB
   Layer 7
        |
        v
Application Routing


TCP / UDP / TLS
        |
        v
       NLB
   Layer 4
        |
        v
High Performance + Static IP


IP Packets / GENEVE
        |
        v
      GWLB
   Layer 3
        |
        v
Firewall + Security Inspection
```

## **X. ⚠️ IMPORTANT TECHNICAL CLARIFICATIONS**

A few details from the lecture need clarification using current AWS documentation.

| Instructor's explanation                  | Technical clarification                                                                         |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------- |
| ALB is for HTTP/HTTPS only                | ALB also supports gRPC and WebSockets.                                                          |
| NLB supports TCP/UDP                      | It also supports TLS and currently supports QUIC listeners.                                     |
| ALB provides a static DNS                 | It provides a DNS hostname, but not a fixed IP address.                                         |
| NLB provides static IP through Elastic IP | Correct. An Elastic IP can be associated with each enabled AZ.                                  |
| CLB retired in 2023                       | Not completely retired; AWS still documents it but recommends migration.                        |
| ELB guarantees it will always work        | AWS manages its infrastructure and availability, but no load balancer guarantees zero downtime. |

Sources:&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Elastic Load Balancing+4



### **One more important relationship: ELB and Auto Scaling Groups**

```
                Users
                  |
                  v
             Load Balancer
                  |
             Target Group
                  |
          -------------------
          |        |        |
         EC2      EC2      EC2
          |        |        |
          -------------------
                  |
          Auto Scaling Group
                  |
          Controls EC2 Capacity
```

- ELB distributes incoming traffic.
- Target Groups identify the backend targets receiving traffic.
- Health checks determine which targets are healthy.
- Auto Scaling Groups adjust the number of EC2 instances.

**Remember:** Load Balancer distributes traffic; Auto Scaling Group manages capacity.

## **XI. 🧑‍💻 ENGINEER MENTAL MODEL**

Think of a load balancer as a traffic manager.

- ALB understands application-level requests and routes them based on HTTP information.
- NLB handles network-level connections when performance and static IP requirements matter.
- GWLB directs network traffic through security appliances for inspection.
- CLB is the older-generation option.

The biggest architectural decision is:

**Are you balancing application requests, network connections, or security inspection traffic?**

That determines which load balancer you choose.

## **XII. 📝 MEMORY CARD**

| Question                          | Answer                                             |
| --------------------------------- | -------------------------------------------------- |
| What is ELB?                      | AWS-managed traffic distribution service           |
| Why use ELB?                      | Distribute traffic across multiple backend targets |
| ALB layer?                        | Layer 7                                            |
| ALB protocols?                    | HTTP, HTTPS, gRPC                                  |
| NLB layer?                        | Layer 4                                            |
| NLB protocols?                    | TCP, UDP, TLS                                      |
| NLB special feature?              | Static IP / Elastic IP                             |
| NLB performance?                  | Millions of requests per second                    |
| GWLB layer?                       | Layer 3                                            |
| GWLB protocol?                    | GENEVE                                             |
| GWLB purpose?                     | Distribute traffic across security appliances      |
| GWLB examples?                    | Firewall, IDS, IPS, DPI                            |
| CLB?                              | Previous-generation load balancer                  |
| Who manages ELB infrastructure?   | AWS                                                |
| Who distributes incoming traffic? | ELB                                                |
| Who adjusts EC2 capacity?         | Auto Scaling Group                                 |

### **Official AWS documentation**

1. [Elastic Load Balancing overview](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html?utm_source=chatgpt.com)
2. [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html?utm_source=chatgpt.com)
3. [Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html?utm_source=chatgpt.com)
4. [Gateway Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html?utm_source=chatgpt.com)
5. [Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/?utm_source=chatgpt.com)

**Final takeaway:**

```
ELB = Distribute incoming traffic

ALB  = Application-level routing (Layer 7)
NLB  = Network-level routing (Layer 4)
GWLB = Security traffic inspection (Layer 3)
CLB  = Previous-generation load balancer
```

---------------
# **Why Do We Need Network-Level Routing (Layer 4) If We Already Have Application-Level Routing (Layer 7)?**

The key is understanding that **Layer 4 and Layer 7 solve different problems.**

- **Layer 4 (NLB):** Decides where to send a network connection.
- **Layer 7 (ALB):** Decides where to send an application request based on its content.

Let's understand this from end to end.

## **1. First, understand the difference**

Imagine you have an application with two backend services:

```
             Application
                  |
          -----------------
          |               |
      Users Service   Orders Service
```

You receive two types of requests:

```
/users  → Users Service
/orders → Orders Service
```

An ALB can inspect the HTTP request and understand the URL path.

For example:

- `/users` → Users Service
- `/orders` → Orders Service

But here's the important question:

**How does the request reach the ALB in the first place?**

That's where Layer 4 becomes useful.

## **2. Complete flow: NLB → ALB → Application**

Imagine an organization has a very large application infrastructure.

It wants:

- A fixed IP address for incoming connections.
- High network performance.
- Application-level routing to different backend services.

It can use NLB and ALB together.

[Network Load Balancer - KodeKloud](https://images.openai.com/static-rsc-4/MF3i55DAoUMY69AwJeEjO3dW069bfMi1YSkP6sCljwluAiwsLQIca0t6CIMlRI1U-KFjzB7oczG_kM2q9eP2b4lu4GGTN4zbhPt3hA3QDK550PUJhZ7jgbstVB-87HjzdzOdjdg4qvE_eY54sQMy3zXXtHGLyv1q0xvoIyW8pAM?purpose=inline)

[notes.kodekloud.com](https://notes.kodekloud.com/docs/AWS-Certified-Developer-Associate/Load-Balancing-AutoScaling/Network-Load-Balancer?utm_source=chatgpt.com)

```
                 USER
                  |
                  | 1. Connect using TCP
                  v
          NETWORK LOAD BALANCER
                 (Layer 4)
                  |
                  | 2. Forwards connection
                  v
         APPLICATION LOAD BALANCER
                 (Layer 7)
                  |
                  | 3. Inspects HTTP request
                  |
             -------------
             |           |
             v           v
        /users         /orders
             |           |
             v           v
       Users Service  Orders Service
             |           |
             -------------
                  |
                  v
              RESPONSE
                  |
                  v
                 USER
```

### **Step-by-step**

**Step 1: User sends a request**

The user wants to access:

```
https://example.com/orders
```

**Step 2: NLB receives the connection**

- NLB operates at Layer 4.
- It handles the incoming TCP connection.
- It forwards the connection to its registered target, which could be an ALB.
- It does not need to inspect the HTTP URL `/orders`.

**Step 3: ALB receives the request**

Now the ALB operates at Layer 7.

It understands the HTTP request and inspects:

```
/orders
```

It identifies the appropriate backend service.

**Step 4: ALB routes the request**

```
/orders → Orders Service
```

The Orders Service processes the request.

**Step 5: Response returns**

The response travels back through the networking path to the user.

## **3. But why not just use ALB directly?**

This is the most important part.

Because sometimes you don't need application-level intelligence at the network entry point.

Consider these requirements:

| Requirement                   | Appropriate choice |
| ----------------------------- | ------------------ |
| Fixed IP address              | NLB                |
| TCP/UDP traffic distribution  | NLB                |
| Very high network performance | NLB                |
| Route based on URL path       | ALB                |
| Route based on hostname       | ALB                |
| HTTP request inspection       | ALB                |

**The key difference:**

NLB handles network connections without needing to understand the application request.

ALB understands application requests and can make intelligent routing decisions.

They can complement each other rather than replace each other.

Also, don't assume ALB cannot scale. AWS manages its infrastructure too. NLB is not simply a faster ALB; it serves different networking requirements.

## **4. Where does GWLB fit?**

GWLB solves another problem entirely: **security inspection before traffic reaches the application.**

```
              USER
                |
                v
         Incoming Traffic
                |
                v
        GATEWAY LOAD BALANCER
              (GWLB)
                |
                v
       SECURITY APPLIANCES
          Running on EC2
                |
         Firewall / IDS / IPS
                |
                v
       Inspected Traffic
                |
                v
        Application Entry
                |
                v
               ALB
                |
          -------------
          |           |
          v           v
       Users       Orders
       Service     Service
```

The flow:

1. Traffic enters the network.
2. GWLB forwards it to a security appliance.
3. The appliance inspects the traffic.
4. Approved traffic continues towards the application.
5. ALB examines the HTTP request.
6. ALB routes it to the appropriate application service.
7. The application responds to the user.

GWLB is not normally a replacement for ALB or NLB. It provides a security inspection layer.

## **5. Remember this simple mental model**

Think of entering an airport:

```
Layer 4 (NLB)
    ↓
Which network connection should go where?

Layer 3 (GWLB)
    ↓
Does the network traffic need security inspection?

Layer 7 (ALB)
    ↓
Which application should handle this request?
```

**One important clarification:** These are different responsibilities, not mandatory sequential steps. You don't need all three load balancers in every architecture.

**Final takeaway:**

- NLB = Network connection distribution.
- ALB = Application request routing.
- GWLB = Security traffic inspection.

The reason we have all three is that **moving network traffic, understanding application requests, and inspecting traffic for security are three different engineering problems.**

-------------------

# **End-to-End Traffic Flow: GWLB → NLB → ALB → Multiple Applications → EC2 Instances**

Now I understand what you're asking.

You're not asking how the load balancers work. You're asking:

**When a load balancer receives traffic, what are the actual different destinations it can choose from? Are they different applications, different networks, different replicas, or different EC2 instances?**

Let's take ONE architecture and follow a request from the internet to the actual application.

## **1. Imagine this real-world architecture**

Suppose an e-commerce company has three independent application services:

1. User Service
2. Order Service
3. Payment Service

Each service has multiple EC2 instances (replicas) to handle workload.

Additionally, the company has security appliances to inspect incoming traffic.

OUR EXAMPLE INFRASTRUCTURE

```
                         INTERNET
                             |
                             |
                     Incoming Request
                             |
                             v
                 GATEWAY LOAD BALANCER
                         (GWLB)
                             |
                Distributes traffic to
                 security appliances
                             |
               -------------------------
               |           |           |
               v           v           v
             IDS #1      IPS #2      Firewall #3
               |           |           |
               -------------------------
                             |
                       Inspected Traffic
                             |
                             v
                  NETWORK LOAD BALANCER
                          (NLB)
                             |
                 Distributes connections
                             |
                -------------------------
                |           |           |
                v           v           v
             Network A   Network B   Network C
                |           |           |
                v           v           v
              ALB-1       ALB-2       ALB-3
                |           |           |
                v           v           v
          Application-level routing
```

Now let's understand what each destination actually represents.

## **2. First: GWLB decides which security appliance receives traffic**

Suppose the incoming request reaches GWLB.

The company has three security appliances:

```
              GWLB
                |
       -------------------
       |        |        |
       v        v        v
     IDS #1   IPS #2   Firewall #3
```

These are separate EC2-based security appliances.

GWLB distributes traffic across these appliances using its target group.

**Important:** These are NOT three replicas of your e-commerce application. They are security systems performing different inspection functions.

The traffic is inspected and forwarded through the GWLB architecture.

## **3. Second: NLB decides which network/application entry point receives traffic**

Now the inspected traffic reaches NLB.

Imagine the company has three separate application environments:

```
                    NLB
                     |
          -----------------------
          |          |          |
          v          v          v
       Network A  Network B  Network C
          |          |          |
          v          v          v
        ALB-1      ALB-2      ALB-3
```

What are these three destinations?

They could represent:

- Different application environments.
- Different network entry points.
- Different application clusters.
- Different regional or service endpoints, depending on architecture.

For our example, let's say:

| Destination | Purpose                         |
| ----------- | ------------------------------- |
| ALB-1       | Main e-commerce application     |
| ALB-2       | Internal enterprise application |
| ALB-3       | Partner-facing application      |

NLB distributes connections to its configured targets.

**Important:** NLB does not inspect `/orders` or `/payments` to decide which application should receive the request. Its decision is based on network-level load-balancing behaviour and configured targets.

Also, these three networks are illustrative architecture choices, not three destinations that every NLB automatically discovers.

## **4. Third: ALB decides which application service receives the request**

Suppose NLB forwards our request to ALB-1.

Now ALB can inspect the HTTP request.

Imagine the request is:

```
https://shop.example.com/orders
```

ALB has configured routing rules:

```
                   ALB-1
                      |
           -----------------------
           |          |          |
           v          v          v
        /users     /orders    /payments
           |          |          |
           v          v          v
       User TG     Order TG   Payment TG
```

Now we have three different application services.

These are not necessarily separate networks. They are separate logical application components.

ALB decides which service should handle the request based on the HTTP routing rules.

## **5. Fourth: The selected application service has multiple EC2 replicas**

Now we reach the part you're particularly interested in.

Suppose ALB identifies `/orders`.

It forwards the request to the Order Service target group.

But the Order Service has three EC2 instances:

```
                  Order Target Group
                          |
                ---------------------
                |         |         |
                v         v         v
              EC2 #1    EC2 #2    EC2 #3
              Order     Order     Order
              Service   Service   Service
```

These three instances are replicas of the same application service.

They run the same application code and can independently process Order Service requests.

The ALB distributes incoming requests across healthy registered targets according to its routing and balancing configuration.

**This is where horizontal scaling happens at the application backend level.**

If traffic increases, an Auto Scaling Group can add more EC2 instances:

```
Before:

Order Service
     |
  ---------
  |   |   |
 EC1 EC2 EC3


After scaling out:

Order Service
     |
  -----------------
  |   |   |   |   |
 EC1 EC2 EC3 EC4 EC5
```

## **6. Put everything together: ONE complete request**

Let's follow a customer placing an order.

END-TO-END ARCHITECTURE

```
                 CUSTOMER
                     |
                     | HTTPS Request
                     | /orders
                     v
          +----------------------+
          |         GWLB         |
          |   Security Routing   |
          +----------------------+
                     |
              ----------------
              |      |       |
              v      v       v
             IDS    IPS   Firewall
              |      |       |
              ----------------
                     |
              Inspected Traffic
                     |
                     v
          +----------------------+
          |         NLB          |
          | Connection Routing  |
          +----------------------+
                     |
              ----------------
              |      |       |
              v      v       v
            ALB-1  ALB-2   ALB-3
              |
              | Selected application entry
              v
          +----------------------+
          |         ALB          |
          | HTTP Routing Rules  |
          +----------------------+
                     |
             Checks URL: /orders
                     |
              ----------------
              |      |       |
              v      v       v
            Users  Orders  Payments
                     |
                     v
              Order Target Group
                     |
              ----------------
              |      |       |
              v      v       v
            EC2-1  EC2-2   EC2-3
                     |
                     v
              Order Processing
                     |
                     v
              Database / Storage
                     |
                     v
                  RESPONSE
                     |
                     v
                  CUSTOMER
```

## **7. The most important distinction: Three different levels of destinations**

| Load Balancer    | What are its destinations?                              | What is being distributed?           |
| ---------------- | ------------------------------------------------------- | ------------------------------------ |
| GWLB             | Security appliances (EC2-based firewalls, IDS, IPS)     | Network traffic for inspection       |
| NLB              | Configured network targets (EC2, ALB, IP targets, etc.) | Network connections                  |
| ALB              | Application target groups (Users, Orders, Payments)     | HTTP application requests            |
| ALB target group | Individual EC2 instances running the selected service   | Requests across application replicas |

**One subtle but important point:** A target group is not necessarily a separate application. It is a logical collection of registered targets. Those targets could be EC2 instances, IP addresses, or other supported resources.

## **8. Remember this mental model**

Think of it as a hierarchy:

```
GWLB
  |
  | Which security appliance should inspect traffic?
  |
  v
NLB
  |
  | Which network endpoint should receive this connection?
  |
  v
ALB
  |
  | Which application service should process this request?
  |
  v
Target Group
  |
  | Which healthy application replica should handle it?
  |
  v
EC2 Instance
  |
  v
Actual Application Processing
```

**One final clarification:** This is an illustrative architecture, not a mandatory AWS request path. You might use only an ALB with multiple target groups, or an NLB directly in front of EC2 instances. GWLB is introduced only when security appliance inspection is required.

The fundamental concept to retain is:

**A load balancer distributes traffic among its configured targets. What those targets represent depends on the architectural layer and the purpose of the load balancer.**

---------------

# **Amazon EC2 Auto Scaling Groups (ASG) – Automatic Scaling, Capacity Management & Load Balancer Integration**

## **I. 🧠 WHAT IS AN AUTO SCALING GROUP?**

An **Auto Scaling Group (ASG)** is an AWS service that automatically manages the number of EC2 instances running your application based on configured capacity requirements and scaling policies.

Its primary responsibility is to:

- Automatically add EC2 instances when workload increases (**Scale Out**).
- Automatically remove EC2 instances when workload decreases (**Scale In**).
- Maintain a minimum and maximum number of EC2 instances.
- Replace unhealthy EC2 instances with new ones.
- Integrate with Elastic Load Balancing to distribute traffic across available instances.

**Simple mental model:**

```
ELB → Distributes incoming traffic
ASG → Manages the number of EC2 instances
EC2 → Runs the actual application
```

## **II. 🎯 WHY DO WE NEED AUTO SCALING GROUPS?**

### **Problem: Application workload changes over time**

Consider an e-commerce website.

Its traffic changes depending on user activity:

```
          WEBSITE TRAFFIC

Daytime    ████████████████  High
Evening    ███████████       Medium
Night      ███               Low
```

For example:

- Daytime → More users shopping → Higher workload.
- Nighttime → Fewer users shopping → Lower workload.
- Sales events → Sudden traffic increases.

If we permanently run 10 EC2 instances:

- During the day, 10 instances might be necessary.
- During the night, perhaps only 2 are required.
- Keeping all 10 running wastes money.

**Solution: Auto Scaling Group**

Automatically adjust the number of EC2 instances according to workload.

```
High Traffic  → Add EC2 instances → Scale Out
Low Traffic   → Remove EC2 instances → Scale In
```

This is one of the core benefits of cloud elasticity.

## **III. ⚙️ HOW DOES AN AUTO SCALING GROUP WORK?**

An ASG manages EC2 instances within three important capacity settings.

### **1. Minimum Capacity**

The minimum number of EC2 instances that the ASG should maintain.

Example:

```
Minimum = 1
```

Even when traffic is very low, the ASG maintains at least one instance, subject to successful instance launches and other constraints.

### **2. Desired Capacity**

The number of EC2 instances the ASG should ideally maintain.

Example:

```
Desired Capacity = 2
```

The ASG attempts to maintain two instances.

If only one instance is running, it launches another.

If three instances are running, it can terminate one to return to the desired capacity, depending on the circumstances and scaling configuration.

### **3. Maximum Capacity**

The maximum number of EC2 instances the ASG is allowed to maintain.

Example:

```
Maximum = 5
```

The ASG cannot scale beyond five instances.

### **Complete Example**

## **Auto Scaling Group Capacity**

# **1**

**Minimum**

Always maintain at least one

# **2**

**Desired**

Target running capacity

# **5**

**Maximum**

Never intentionally exceed five

**Possible scaling behaviour**

```
Low Traffic       Normal Traffic       High Traffic
    1                  2                   5
   EC2                EC2                 EC2
   EC2                EC2                 EC2
   EC2                EC2                 EC2
   EC2                EC2                 EC2
   EC2                EC2                 EC2
```

Illustrative instance counts, not actual instance icons.

**Remember:**

- Minimum = Lower capacity boundary.
- Desired = Target capacity.
- Maximum = Upper capacity boundary.

## **IV. 📈 SCALE OUT AND SCALE IN**

### **1. Scale Out**

When workload increases, the ASG launches additional EC2 instances.

```
Before:

ASG
 |
 EC2 #1


Traffic increases
       |
       v

After:

ASG
 |
 -----------------
 |       |       |
EC2 #1  EC2 #2  EC2 #3
```

### **2. Scale In**

When workload decreases, the ASG terminates unnecessary EC2 instances.

```
Before:

ASG
 |
 -----------------
 |       |       |
EC2 #1  EC2 #2  EC2 #3


Traffic decreases
       |
       v

After:

ASG
 |
 EC2 #1
```

**Important:** Scaling decisions are controlled by configured scaling policies, scheduled actions, or other capacity-management settings. The ASG does not automatically know that traffic has increased unless its scaling configuration provides the relevant signals.

## **V. 🔗 AUTO SCALING GROUP + LOAD BALANCER**

This is one of the most important relationships in this lecture.

Both services work together but perform different responsibilities.

- ASG → Creates and removes EC2 instances.
- Load Balancer → Distributes incoming traffic across registered healthy instances.

### **Initial Architecture: One EC2 Instance**

```
              USERS
                |
                v
        LOAD BALANCER (ELB)
                |
                v
              EC2 #1
                |
             Application
```

Initially, the ASG might maintain only one EC2 instance.

The load balancer forwards incoming traffic to that instance.

### **Traffic increases: ASG scales out**

Suppose more users start accessing the website.

The ASG launches two additional EC2 instances.

```
              USERS
                |
                v
        LOAD BALANCER (ELB)
                |
         -----------------
         |       |       |
         v       v       v
       EC2 #1  EC2 #2  EC2 #3
         |       |       |
         -----------------
             Application
```

**What happens automatically?**

1. ASG launches new EC2 instances.
2. The instances are registered with the associated load balancer's target group.
3. The load balancer performs health checks.
4. Once targets are healthy, they become eligible to receive traffic.
5. Incoming traffic can now be distributed across all healthy instances.

### **Traffic decreases: ASG scales in**

When traffic decreases:

1. ASG decides that fewer instances are required.
2. It selects instances for termination.
3. The selected instances are deregistered from the load balancer.
4. The load balancer stops sending new traffic to them.
5. ASG terminates the instances.

This helps prevent new requests from being routed to instances that are being removed.

**Important relationship:**

```
ASG launches EC2
       |
       v
Registers with ELB Target Group
       |
       v
Health checks
       |
       v
Receives traffic


ASG terminates EC2
       |
       v
Deregisters from Target Group
       |
       v
Stops receiving new traffic
       |
       v
Instance terminated
```

## **VI. ⚠️ WHAT IF AN EC2 INSTANCE BECOMES UNHEALTHY?**

An ASG also helps maintain application availability by replacing unhealthy instances.

Imagine an application bug causes an EC2 instance to become unhealthy.

```
Before:

       LOAD BALANCER
             |
       -------------
       |     |     |
       v     v     v
     EC2#1 EC2#2 EC2#3
     Healthy Failed Healthy
```

### **What happens?**

1. Health checks identify that an instance is unhealthy.
2. The load balancer stops routing normal traffic to that unhealthy target.
3. The ASG detects the unhealthy instance through its configured health checks.
4. The ASG terminates the unhealthy instance.
5. The ASG launches a replacement EC2 instance.
6. The replacement registers with the load balancer.
7. After becoming healthy, it starts receiving traffic.

```
Before:

EC2 #1   EC2 #2   EC2 #3
Healthy  Failed   Healthy


After replacement:

EC2 #1   EC2 #4   EC2 #3
Healthy  Healthy  Healthy
```

**Important technical distinction:**

ELB health checks and ASG health checks are related but not identical.

- ELB health checks determine whether a target should receive traffic.
- ASG health checks determine whether an instance should be replaced.

The ASG must be configured to use ELB health checks if you want load-balancer-detected failures to trigger instance replacement. EC2 health checks are also used by default. [AWS: Auto Scaling health checks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-checks-overview.html?utm_source=chatgpt.com).

## **VII. 💰 COST OPTIMIZATION THROUGH ELASTICITY**

Another major benefit of ASG is cost optimization.

Without Auto Scaling:

```
Daytime:   10 EC2 instances
Nighttime: 10 EC2 instances
```

Even when demand is low, you continue paying for all running instances.

With Auto Scaling:

```
Daytime:   10 EC2 instances
Nighttime:  2 EC2 instances
```

You adjust computing capacity according to actual workload.

**Benefits:**

- Avoid unnecessary EC2 instances.
- Pay for the capacity you actually use.
- Automatically accommodate workload fluctuations.
- Maintain application capacity without permanently overprovisioning.

Remember: ASG itself does not make EC2 free. You still pay for running instances and other associated AWS resources.

## **VIII. ⚖️ IMPORTANT DISTINCTIONS**

| Component     | Responsibility                       |
| ------------- | ------------------------------------ |
| EC2           | Runs the application                 |
| ELB           | Distributes traffic                  |
| Target Group  | Groups backend targets               |
| ASG           | Manages EC2 instance capacity        |
| Health Checks | Identify unhealthy targets/instances |

### **How everything connects**

```
              USERS
                |
                v
        ELASTIC LOAD BALANCER
                |
                v
           TARGET GROUP
                |
        -------------------
        |        |        |
       EC2      EC2      EC2
        |        |        |
        -------------------
                |
        AUTO SCALING GROUP
                |
        -------------------
        |                 |
     Scale Out          Scale In
        |                 |
    Add EC2            Remove EC2
```

The ASG and ELB work together to provide elasticity and availability.

## **IX. 🧑‍💻 ENGINEER MENTAL MODEL**

Think of an Auto Scaling Group as an automatic workforce manager.

- Minimum capacity = Minimum employees you always need.
- Desired capacity = Number of employees you currently want.
- Maximum capacity = Maximum employees you are allowed to hire.
- Scale Out = Hire additional employees.
- Scale In = Reduce unnecessary employees.
- Health Checks = Identify employees who cannot perform their job and replace them.

**The biggest thing to remember:** A load balancer cannot create additional servers. It only distributes traffic. An Auto Scaling Group creates, removes and replaces EC2 instances so the load balancer has the appropriate backend capacity.

## **X. 📝 MEMORY CARD**

| Question                                    | Answer                                          |
| ------------------------------------------- | ----------------------------------------------- |
| What is ASG?                                | Automatically manages EC2 instance capacity     |
| Why use ASG?                                | Handle changing workloads and maintain capacity |
| Scale Out?                                  | Add EC2 instances                               |
| Scale In?                                   | Remove EC2 instances                            |
| Minimum Capacity?                           | Lowest configured capacity                      |
| Desired Capacity?                           | Target capacity                                 |
| Maximum Capacity?                           | Highest configured capacity                     |
| What happens when an instance is unhealthy? | ASG can terminate and replace it                |
| How does ASG integrate with ELB?            | Automatically registers/deregisters instances   |
| Main cost benefit?                          | Avoid unnecessary running instances             |
| Who distributes traffic?                    | ELB                                             |
| Who manages EC2 capacity?                   | ASG                                             |

### **Official AWS documentation**

- [Amazon EC2 Auto Scaling – Overview](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html?utm_source=chatgpt.com)
- [ASG Capacity Settings](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-capacity-limits.html?utm_source=chatgpt.com)
- [ASG and Elastic Load Balancing](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html?utm_source=chatgpt.com)
- [ASG Health Checks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-checks-overview.html?utm_source=chatgpt.com)

**Final takeaway:**

```
Changing Workload
       |
       v
Auto Scaling Group
       |
       +---- High workload → Add EC2
       |
       +---- Low workload → Remove EC2
       |
       +---- Unhealthy EC2 → Replace EC2
                         |
                         v
                  Load Balancer
                         |
                         v
               Distributes Traffic
               Across Healthy EC2s
```

------------------

# **Auto Scaling Group (ASG) – Scaling Strategies**

AWS provides different scaling strategies to adjust the number of EC2 instances in an Auto Scaling Group (ASG), depending on whether demand changes manually, dynamically, on a schedule, or predictably.

## **I. 🧠 WHAT ARE THE SCALING STRATEGIES?**

There are **five main strategies** covered in this lecture:

| Strategy           | How it works                                                        | Best suited for                                  |
| ------------------ | ------------------------------------------------------------------- | ------------------------------------------------ |
| Manual Scaling     | Manually change desired capacity                                    | Occasional, controlled changes                   |
| Simple Scaling     | CloudWatch alarm triggers a fixed scaling action                    | Basic reactive scaling                           |
| Step Scaling       | CloudWatch alarm triggers scaling actions based on alarm thresholds | Reactive scaling with different adjustment sizes |
| Target Tracking    | Automatically maintains a chosen metric near a target               | General-purpose automatic scaling                |
| Scheduled Scaling  | Scale at predefined times                                           | Known traffic patterns                           |
| Predictive Scaling | Uses machine learning to forecast demand and scale in advance       | Recurring, predictable traffic patterns          |

*Note: The instructor groups Simple and Step Scaling under Dynamic Scaling. Target Tracking is also a dynamic scaling policy.*

## **II. 🎯 HOW EACH STRATEGY WORKS**

### **1. Manual Scaling**

You manually change the ASG's desired capacity.

Example:

```
Desired capacity: 1 → 2
Desired capacity: 2 → 1
```

- No automatic demand detection is involved.
- Useful for one-time or controlled capacity changes.
- The ASG continues its normal automatic scaling activities afterward, if policies are configured.

### **2. Dynamic Scaling**

Automatically adjusts capacity in response to changing demand.

There are three important policy types:

**A. Simple Scaling**

You define:

1. A CloudWatch alarm.
2. A fixed scaling action.

Example:

```
Average CPU > 70% for 5 minutes
    → Add 2 EC2 instances

Average CPU < 30% for 10 minutes
    → Remove 1 EC2 instance
```

The scaling action uses a predefined adjustment. Simple Scaling also has cooldown behavior, so it waits before responding to another scaling alarm.

**B. Step Scaling**

Similar to Simple Scaling, but the adjustment can vary depending on how far the metric crosses the alarm threshold.

Example:

```
CPU utilization:

60% → Add 1 instance
75% → Add 2 instances
85% → Add 4 instances
```

This gives you more control over how aggressively the ASG responds to demand.

**C. Target Tracking Scaling**

You define a target metric value, and AWS automatically adjusts capacity to maintain that target.

Example:

```
Target average CPU utilization = 40%

CPU rises above target → Scale out
CPU falls below target → Scale in
```

You don't manually define how many instances to add or remove. AWS manages the scaling adjustments.

Think of it like a thermostat: set the desired temperature, and it automatically adjusts.

### **3. Scheduled Scaling**

Scale based on a known date and time.

Example:

```
Every Friday at 5 PM
    → Increase minimum capacity to 10 EC2 instances

After peak demand
    → Reduce capacity according to another scheduled action
```

Useful when traffic patterns are known in advance.

Examples:

- E-commerce traffic during predictable sales.
- Increased workload during business hours.
- Scheduled batch-processing workloads.

### **4. Predictive Scaling**

Uses machine learning to analyze historical traffic patterns and forecast future demand.

Example:

```
Historical traffic:

Monday–Friday:
    9 AM → Traffic increases
    12 PM → Traffic peaks
    3 PM → Traffic decreases

Predictive Scaling:
    Forecasts the upcoming traffic
        ↓
    Launches EC2 instances in advance
        ↓
    Capacity is ready before demand increases
```

**Why is this useful?**

Dynamic Scaling reacts when demand changes. Predictive Scaling prepares capacity before the expected demand arrives.

This is especially useful when:

- Traffic follows recurring daily or weekly patterns.
- EC2 instances take time to initialize.
- You want to avoid waiting for reactive scaling during predictable traffic spikes.

## **III. 🔗 IMPORTANT RELATIONSHIPS**

```
CloudWatch Metrics
       ↓
CloudWatch Alarms
       ↓
Simple / Step Scaling
       ↓
ASG adjusts EC2 capacity
```

Target Tracking manages its own CloudWatch alarms:

```
Target Metric + Target Value
       ↓
Target Tracking Policy
       ↓
AWS-managed CloudWatch Alarms
       ↓
ASG adjusts EC2 capacity
```

Predictive Scaling:

```
Historical Traffic Data
       ↓
Machine Learning Forecast
       ↓
Predict Future Capacity Requirements
       ↓
Launch EC2 Instances in Advance
```

## **IV. ⚖️ KEY DIFFERENCES**

| Strategy        | Main idea                     | Scaling behavior |
| --------------- | ----------------------------- | ---------------- |
| Manual          | Engineer decides              | Manual           |
| Simple          | Alarm + fixed adjustment      | Reactive         |
| Step            | Alarm + different adjustments | Reactive         |
| Target Tracking | Maintain a target metric      | Reactive         |
| Scheduled       | Known date/time               | Proactive        |
| Predictive      | Forecast future demand        | Proactive        |

**The key difference:**

- **Simple / Step:** You decide how many instances to add or remove.
- **Target Tracking:** You decide the target; AWS decides the capacity adjustment.
- **Scheduled:** You decide when scaling should happen.
- **Predictive:** AWS forecasts when capacity will be needed.

## **V. ⚠️ IMPORTANT AWS CORRECTIONS**

1\. **Simple vs Step Scaling:** The instructor groups them together because both use CloudWatch alarms, but they are not identical. Simple Scaling uses a single adjustment; Step Scaling supports different adjustments based on the size of the alarm breach. AWS generally recommends Target Tracking or Step Scaling over Simple Scaling.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EC2 Auto Scaling+1



2\. **Predictive Scaling is not simply a one-time forecast:** AWS analyzes up to 14 days of historical metrics and forecasts capacity requirements for the next 48 hours. The forecast is updated every six hours. The selected metric needs at least 24 hours of data to begin forecasting.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EC2 Auto Scaling



3\. **Predictive + Dynamic Scaling:** They can work together. Predictive Scaling prepares for expected demand, while Dynamic Scaling handles unexpected changes beyond the forecast.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EC2 Auto Scaling+1



## **VI. 🧑‍💻 ENGINEER MENTAL MODEL**

Think about scaling in two ways:

```
REACTIVE SCALING
Demand increases → Detect change → Add capacity

PROACTIVE SCALING
Expected demand increases → Prepare capacity → Demand arrives
```

- Use **Target Tracking** as a common starting point for automatic scaling.
- Use **Step Scaling** when you need more control over scaling adjustments.
- Use **Scheduled Scaling** when demand follows a known schedule.
- Use **Predictive Scaling** when demand follows recurring patterns that can be forecast.

## **VII. 📝 MEMORY CARD**

- **Manual:** I change desired capacity myself.
- **Simple:** CloudWatch alarm triggers a fixed scaling adjustment.
- **Step:** CloudWatch alarm triggers different adjustments based on the breach.
- **Target Tracking:** Maintain a target metric automatically.
- **Scheduled:** Scale at a predefined time.
- **Predictive:** Forecast demand and provision capacity in advance.

**Official AWS documentation:**

- [Choose your scaling method](https://docs.aws.amazon.com/autoscaling/ec2/userguide/scaling-overview.html?utm_source=chatgpt.com)
- [Dynamic Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html?utm_source=chatgpt.com)
- [Target Tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html?utm_source=chatgpt.com)
- [Predictive Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html?utm_source=chatgpt.com)

---------------