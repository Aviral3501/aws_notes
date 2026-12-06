# **Amazon EBS (Elastic Block Store) for EC2**

## **I. 🧠 What is EBS?**

**EBS is persistent block storage for EC2 instances.**

Think of it as a network-attached hard drive that stores data independently of the EC2 instance's lifecycle.

Example: Your EC2 instance runs a data-processing application. Its EBS volume stores the operating system, application files and data.

## **II. 🎯 Why do we need it?**

- **Persistence:** Data can survive EC2 termination if the volume is retained.
- **Reusability:** Detach a volume and attach it to another compatible EC2 instance.
- **Flexibility:** Attach multiple EBS volumes to one instance.
- **Recovery:** Use snapshots to back up and recreate volumes.

## **III. 🏗️ How does it work?**

```
AWS Region
   |
   ├── Availability Zone A
   |       |
   |       ├── EC2 Instance
   |       |       |
   |       |       ├── EBS Volume 1 (Root)
   |       |       └── EBS Volume 2 (Data)
   |       |
   |       └── EBS Volume 3 (Unattached)
   |
   └── Availability Zone B
           |
           └── Separate EBS Volume
```

**Important characteristics:**

1. EBS is network-attached storage, not a physical disk inside the EC2 host.
2. An EBS volume is created in a specific Availability Zone.
3. It can normally attach to one EC2 instance at a time. Some EBS volume types support Multi-Attach, but only under specific conditions.
4. One EC2 instance can have multiple EBS volumes.
5. Volumes can exist without being attached to an instance.
6. EBS capacity is provisioned in GB; performance characteristics depend on the volume type and configuration.

## **IV. 📍 Snapshots: Moving and backing up EBS data**

An EBS volume normally belongs to one Availability Zone.

**Problem:** You have a volume in AZ-A but need its data in AZ-B.

**Solution:**

```
EBS Volume (AZ-A)
       ↓
Create Snapshot
       ↓
Create New EBS Volume (AZ-B)
       ↓
Attach to EC2 (AZ-B)
```

A snapshot is a point-in-time backup of an EBS volume. It can be used to create another volume in a different AZ.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EBS+1



## **V. ⚠️ Delete on Termination — Important for exams**

This setting determines whether an EBS volume is deleted when its EC2 instance is terminated.

| Volume                                             | Typical default at launch |
| -------------------------------------------------- | ------------------------- |
| Root EBS volume                                    | Delete                    |
| Additional EBS data volume created through console | Preserve                  |

- **Enabled:** Volume is deleted when EC2 terminates.
- **Disabled:** Volume survives EC2 termination.
- You can change this setting when launching an instance or later.

Important: Defaults can vary depending on how the volume is attached and configured. Always check `DeleteOnTermination`. A retained volume continues to incur storage charges.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud+1



## **VI. ⚖️ Important limitations and corrections**

- **One EC2 → Multiple EBS volumes:** Supported.
- **One EBS → Multiple EC2 instances:** Generally not supported, but specific volume types support Multi-Attach under restricted conditions.
- **Different AZs:** A standard EBS volume cannot directly attach to an instance in another AZ.
- **Performance:** Depends on volume type, provisioned capacity, IOPS and throughput.
- **Cost:** You pay for provisioned storage and applicable performance features, even when a volume is unattached.

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EBS+2

## **VII. 📝 Memory Card**

- **What:** EBS = Persistent block storage for EC2.
- **Why:** Store OS, application files and data independently of an instance.
- **AZ:** Standard EBS volume is AZ-specific.
- **Snapshot:** Backup that can recreate a volume in another AZ.
- **Delete on Termination:** Controls whether the volume survives EC2 termination.
- **Remember:** Terminating EC2 does not automatically mean all EBS data is deleted.

**Engineer mental model:** EC2 is the computer; EBS is its network-attached hard drive. You can replace the computer while retaining the hard drive, provided the volume is preserved.


-----------------
# **EBS Multi-Attach**

**What:** EBS Multi-Attach allows a single EBS volume to be attached to multiple EC2 instances simultaneously.

Normally, one EBS volume attaches to one EC2 instance. Multi-Attach is the exception.

## **1. Important things to know**

- **Supported volume types:** `io1` and `io2` (Provisioned IOPS SSD).
- **Maximum:** Up to 16 Nitro-based EC2 instances.
- **Same AZ:** All attached instances must be in the same Availability Zone.
- **Read/write:** Every attached instance gets read/write access.
- **Boot volume:** Multi-Attach volumes cannot be used as boot volumes.
- **Optional feature:** Must be explicitly enabled; disabled by default.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

  Amazon EBS+1



## **2. Why use it?**

Example: Two EC2 instances need access to the same shared storage.

**Shared EBS Volume (io2)**

**EC2 Instance A**

**EC2 Instance B**

Both instances access the same volume.

Useful for applications that require shared block storage and manage concurrent writes, such as clustered applications.

## **3. Critical limitation**

You cannot simply let multiple servers write to the same standard filesystem (like XFS or EXT4) simultaneously. This can cause data corruption.

You need a **cluster-aware filesystem and proper write coordination** to maintain data consistency.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EBS



## **4. Memory Card**

- **What:** One EBS volume → multiple EC2 instances.
- **Supported:** io1 and io2.
- **Limit:** Up to 16 Nitro instances.
- **Restriction:** Same Availability Zone.
- **Use when:** Multiple instances need shared block storage.
- **Remember:** Multi-Attach is not the same as EFS, which provides shared file storage.

**Exam priority:** Low for Cloud Practitioner. Remember the exception: `io1` and `io2` support EBS Multi-Attach.

Official documentation: [AWS EBS Multi-Attach](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html?utm_source=chatgpt.com).

----------------

# **EBS Snapshots (Backups)**

## **I. What is an EBS Snapshot?**

An **EBS Snapshot** is a point-in-time backup of an EBS volume.

It allows you to restore the volume's data even if the original EBS volume is deleted or lost.

**Mental model:**

- EBS Volume = Working hard drive.
- Snapshot = Backup copy of that hard drive.

## **II. Why do we use snapshots?**

1. **Backup and recovery:** Restore data if a volume is deleted or damaged.
2. **Availability Zone migration:** Create a new EBS volume in another AZ.
3. **Region migration:** Copy snapshots to another AWS Region.
4. **Disaster recovery:** Keep backups in another Region in case the primary Region has a problem.

## **III. How does it work?**

Example: Move an EBS volume from `us-east-1a` to `us-east-1b`.

```
EBS Volume (AZ-A)
       |
       v
Create Snapshot
       |
       v
Snapshot stored in Region
       |
       v
Create New EBS Volume (AZ-B)
       |
       v
Attach to EC2 (AZ-B)
```

**Important:** Snapshots are regional resources, while EBS volumes are AZ-specific.

You cannot directly move an EBS volume between AZs. Use a snapshot to create a new volume in the target AZ.

## **IV. Snapshot consistency: Should you detach the volume?**

**No. You do not need to detach an EBS volume to create a snapshot.**

However, there is an important distinction:

- **Crash-consistent snapshot:** Captures data already written to the volume, similar to what would survive a sudden system crash.
- **Application-consistent snapshot:** Ensures application data is properly flushed and consistent before backup.

For cleaner backups:

1. Pause application writes.
2. Flush pending data to disk or unmount the filesystem.
3. Create the snapshot.
4. Resume writes once the snapshot enters `pending` state.

For a root volume, AWS recommends stopping the EC2 instance before taking the snapshot when practical.

## **V. Important Snapshot Features**

### **1. EBS Snapshot Archive**

Used for snapshots that you rarely need to restore.

- Up to **75% lower storage cost** compared with standard snapshot storage.
- Suitable for long-term backups.
- Minimum archive storage period: **90 days**.
- Restoring can take up to **72 hours**.
- You must restore it to the standard tier before using it.

**Example:** You retain monthly backups for compliance but rarely need to access them.

### **2. EBS Snapshot Recycle Bin**

Protects snapshots against accidental deletion.

- Create a retention rule for snapshots.
- Deleted snapshots matching that rule move into the Recycle Bin.
- You can recover them before the retention period expires.
- Snapshot retention period: **1–365 days**.
- After the retention period, snapshots are permanently deleted.

**Important:** Recycle Bin does not automatically protect every snapshot. You must configure retention rules.

## **VI. Quick Comparison**

| Feature           | Purpose                                | Remember                          |
| ----------------- | -------------------------------------- | --------------------------------- |
| Standard Snapshot | Regular backup                         | Faster access                     |
| Snapshot Archive  | Cheaper long-term storage              | Restore can take up to 72 hours   |
| Recycle Bin       | Protection against accidental deletion | Requires retention rules          |
| Snapshot Copy     | Move backup across AZs/Regions         | Create a new volume from the copy |

## **VII. Engineer Mental Model**

```
EBS Volume
    |
    v
Snapshot
    |
    ├── Restore → New EBS Volume
    |
    ├── Copy → Another AZ / Region
    |
    ├── Archive → Lower storage cost
    |
    └── Delete → Recycle Bin (if rule applies)
```

## **VIII. Memory Card**

- **What:** Snapshot = Point-in-time EBS backup.
- **Why:** Recovery, migration and disaster recovery.
- **Detach required?** No.
- **Move across AZs/Regions?** Copy snapshot or create a volume from it in the target AZ/Region.
- **Archive:** Cheaper storage, slower recovery, 90-day minimum.
- **Recycle Bin:** Recover accidentally deleted snapshots.
- **Remember:** A snapshot is a backup, not a live EBS volume.

Official AWS documentation: [EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html?utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EBS+2


------------

# **How to Move EBS Data Across AWS Regions**

Use **EBS Snapshot Copy** to transfer data between Regions.

### **Process**

Example: Move an EBS volume from `us-east-1` to `ap-south-1` (Mumbai).

```
SOURCE REGION: us-east-1
        |
        v
EC2 + EBS Volume
        |
        v
Create EBS Snapshot
        |
        v
Copy Snapshot to ap-south-1
        |
        v
DESTINATION REGION: ap-south-1
        |
        v
Create New EBS Volume from Snapshot
        |
        v
Attach Volume to EC2 in ap-south-1
```

### **Important points**

1. You cannot directly attach an EBS volume from one Region to an EC2 instance in another Region.
2. Snapshots are regional resources.
3. Use **Copy Snapshot** to copy the backup to the destination Region.
4. Create a new EBS volume from the copied snapshot.
5. Attach that volume to an EC2 instance in the destination Region.
6. You can also encrypt the copied snapshot using a KMS key in the destination Region, if required.
7. Snapshot copying and storage incur charges.

### **When would you use this?**

- **Disaster recovery:** Keep backups in another Region.
- **Migration:** Move workloads to another Region.
- **Global infrastructure:** Replicate data closer to applications in another geographical location.

**Remember:**

- Same Region, different AZ → Create a volume from the snapshot in the target AZ.
- Different Region → Copy the snapshot to the target Region, then create a volume.

Official AWS documentation: [Copy an Amazon EBS snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-copy-snapshot.html?utm_source=chatgpt.com).

----------

# **How Does AWS Handle Changes Between EBS Snapshots?**

**You do NOT need to manually identify or sync the differences. EBS handles this automatically using incremental snapshots.**

## **1. How incremental snapshots work**

Suppose your EBS volume is 100 GB.

| Snapshot   | What happens                             |
| ---------- | ---------------------------------------- |
| Snapshot 1 | First backup: backs up the volume's data |
| Snapshot 2 | Only changes since Snapshot 1 are stored |
| Snapshot 3 | Only changes since Snapshot 2 are stored |

Example:

```
EBS Volume (100 GB)
       |
       v
Snapshot 1 → Initial backup
       |
       | Data changes
       v
Snapshot 2 → Only changed blocks
       |
       | More data changes
       v
Snapshot 3 → Only newly changed blocks
```

AWS automatically tracks the changed blocks. Each snapshot represents a complete point-in-time backup logically, even though subsequent snapshots store only incremental changes.

## **2. What happens when copying snapshots across Regions?**

Example: Replicating EBS backups from `us-east-1` to `ap-south-1`.

```
SOURCE REGION: us-east-1

EBS Volume
    |
    ├── Snapshot 1
    ├── Snapshot 2
    └── Snapshot 3
          |
          v
    Copy Snapshots
          |
          v
DESTINATION REGION: ap-south-1

    Snapshot 1
    Snapshot 2
    Snapshot 3
```

Important:

- The first copied snapshot is generally a full copy.
- Subsequent copies can be incremental if AWS can identify the previous snapshot and the relevant conditions are met.
- AWS handles the incremental block tracking; you don't manually synchronize blocks.
- Snapshot copies are separate regional backups. They are not live synchronization or continuous replication.

## **3. What if I want continuous synchronization?**

EBS Snapshots are primarily for point-in-time backups, not continuous data synchronization.

For continuous or near-real-time replication, consider **AWS Elastic Disaster Recovery (DRS)** or application-level replication, depending on your workload.

## **Remember**

- New snapshot → AWS automatically captures changes since the previous snapshot.
- Cross-Region copy → AWS handles snapshot copying and incremental optimization where supported.
- Snapshot ≠ live synchronization.
- You don't manually compare or transfer changed blocks.

------------------

# **Amazon Machine Image (AMI)**

## **I. What is an AMI?**

An **AMI (Amazon Machine Image)** is a template used to launch EC2 instances.

It contains the configuration required to create an EC2 instance, including:

- Operating system.
- Software and applications.
- Preconfigured settings.
- Storage configuration and associated EBS snapshots (for EBS-backed AMIs).

**Mental model:** AMI = A preconfigured blueprint of an EC2 machine.

## **II. Why do we need AMIs?**

Without AMIs, every time you launch an EC2 instance, you may need to:

1. Install the operating system.
2. Install required software.
3. Configure applications.
4. Set up monitoring tools.
5. Apply required configurations.

With a custom AMI, these configurations are already packaged.

**Result:** Faster and more consistent EC2 deployments.

## **III. Types of AMIs**

| AMI Type            | Description                     | Example                            |
| ------------------- | ------------------------------- | ---------------------------------- |
| AWS-provided AMI    | Provided by AWS                 | Amazon Linux AMI                   |
| Custom AMI          | Created and maintained by you   | Your configured application server |
| AWS Marketplace AMI | Provided by third-party vendors | Preconfigured commercial software  |

**Important:** Marketplace AMIs may have additional licensing or usage charges.

## **IV. How do we create a custom AMI?**

Example: You want to create identical EC2 instances in multiple Availability Zones.

```
1. Launch EC2 Instance (AZ-A)
          |
          v
2. Install software and configure OS
          |
          v
3. Create Custom AMI
          |
          v
4. AWS creates associated EBS snapshots
          |
          v
5. Launch new EC2 instances from AMI
          |
          v
   EC2 (AZ-A)     EC2 (AZ-B)
```

You can stop the original instance before creating the AMI to improve data consistency, particularly when applications are writing data.

AWS can also create an AMI without stopping the instance, but the resulting image may not be application-consistent.

## **V. Important AMI characteristics**

1. **Region-specific:** An AMI is associated with a particular AWS Region.
2. **Cross-Region:** You can copy an AMI to another Region.
3. **Reusable:** Launch multiple EC2 instances from the same AMI.
4. **EBS snapshots:** EBS-backed AMIs use snapshots to preserve their storage.
5. **Maintenance:** You are responsible for updating and maintaining your custom AMIs.

## **VI. AMI vs EBS Snapshot**

| AMI                                       | EBS Snapshot                             |
| ----------------------------------------- | ---------------------------------------- |
| Template for launching EC2                | Backup of an EBS volume                  |
| Can contain OS and software configuration | Captures volume data                     |
| Used to launch EC2 instances              | Used to restore/create EBS volumes       |
| Can reference multiple EBS snapshots      | Represents a point-in-time volume backup |

**The key difference:** An EBS snapshot backs up a disk. An AMI packages the information needed to launch an EC2 instance.

## **VII. Engineer Mental Model**

Think of an AMI as a reusable server template.

Example: You build a Python ETL server with Python, required libraries, monitoring agents and configurations.

Instead of repeating the installation process for 10 EC2 instances, create one custom AMI and launch all 10 from it.

This gives you **standardization, faster deployment and repeatability**.

## **VIII. Memory Card**

- **What:** AMI = EC2 launch template/image.
- **Why:** Reuse preconfigured EC2 environments.
- **Types:** AWS-provided, custom and Marketplace.
- **Cross-Region:** Copy the AMI before using it in another Region.
- **Storage:** EBS-backed AMIs use EBS snapshots.
- **Remember:** Build once, launch many.

-----------------

Yes! **An AMI is conceptually similar to a Docker image**, because both are reusable templates used to create running environments.

However, they operate at different levels.

## **AMI vs Docker Image**

| AMI                                                        | Docker Image                                           |
| ---------------------------------------------------------- | ------------------------------------------------------ |
| Template for an EC2 virtual machine                        | Template for a container                               |
| Includes OS-level configuration, software and applications | Includes application code, dependencies and filesystem |
| Creates an EC2 instance                                    | Creates a container                                    |
| Runs on EC2 infrastructure                                 | Runs through a container runtime                       |
| Usually larger and includes machine-level configuration    | Generally more lightweight                             |

## **Visual mental model**

```
AMI
 ↓
EC2 Instance (Virtual Machine)
 ↓
Operating System + Applications
```

```
Docker Image
 ↓
Docker Container
 ↓
Application + Dependencies
```

## **Example**

Suppose you build a Python data engineering environment.

**With AMI:**

- Install Linux.
- Install Python.
- Install required libraries.
- Configure monitoring.
- Create an AMI.
- Launch multiple identical EC2 instances.

**With Docker:**

- Package Python.
- Include required libraries.
- Build a Docker image.
- Run multiple containers from that image.

**Remember:**

- AMI = Blueprint for a virtual machine.
- Docker Image = Blueprint for a container.

The biggest difference: **AMI creates an entire EC2 machine; Docker creates an isolated application environment.**

--------------

# **AMI vs EC2 vs Docker: What We Learned**

## **1. Core Concepts**

- **EC2:** A virtual server provided by AWS. It runs an operating system (Linux/Windows) and hosts applications.
- **AMI (Amazon Machine Image):** A template used to create EC2 instances. It contains the OS, software and configurations needed to launch a preconfigured server.
- **Docker Image:** A template containing application code, dependencies and its filesystem.
- **Docker Container:** A running instance of a Docker image.
- **Docker Engine:** Software that runs and manages Docker containers.

## **2. How They Work Together**

An EC2 instance can host Docker and run multiple containers.

```
AWS
 |
 EC2 Instance (Virtual Server)
 |
 Operating System (Linux)
 |
 Docker Engine
 |
 ├── Container 1 (Python ETL)
 ├── Container 2 (API)
 └── Container 3 (Monitoring)
```

## **3. AMI vs Docker Image**

| AMI                                   | Docker Image                          |
| ------------------------------------- | ------------------------------------- |
| Template for creating EC2 instances   | Template for creating containers      |
| Contains OS and machine configuration | Contains application and dependencies |
| Creates a virtual machine             | Creates a container                   |
| Used at server/infrastructure level   | Used at application level             |

## **4. Practical Example**

Suppose you want to deploy a Python data engineering application.

**Step 1: Create an AMI**

- Start an EC2 instance.
- Install Linux configurations, Docker and monitoring tools.
- Create a custom AMI.
- Use it to launch multiple similarly configured EC2 instances.

**Step 2: Create a Docker Image**

- Package your Python application.
- Include its required libraries and dependencies.
- Build a Docker image.

**Step 3: Run Containers**

- Run containers from that image on your EC2 instances.
- Multiple containers can run on the same EC2 instance.

## **5. Final Mental Model**

```
AMI → Creates EC2 virtual servers
EC2 → Provides the environment to run workloads
Docker Image → Creates containers
Docker Engine → Runs containers
Container → Runs your application
```

**Remember: AMI is the blueprint for the server; Docker Image is the blueprint for the application environment running inside that server.**

Containers can also run on ECS, EKS and Fargate, not just EC2.

--------------------

# **EC2 Image Builder**

## **I. What is EC2 Image Builder?**

**EC2 Image Builder automates the creation, customization, testing and distribution of AMIs and container images.**

Instead of manually configuring EC2 instances and creating AMIs, you define the process once and AWS automates it.

## **II. Why do we need it?**

Imagine you manage 50 EC2 instances that all need:

- Linux security updates.
- Python and Java installations.
- Monitoring agents.
- Application dependencies.
- Security configurations.

Manually maintaining these configurations is time-consuming and inconsistent.

**EC2 Image Builder automates this process.**

## **III. How does it work?**

```
EC2 Image Builder
       |
       v
Launch Builder EC2 Instance
       |
       v
Install / Update / Configure Software
       |
       v
Create AMI
       |
       v
Launch Test EC2 Instance
       |
       v
Run Validation Tests
       |
       v
Distribute AMI
       |
       v
Use AMI in Multiple Regions
```

### **Four important stages**

1. **Build:** Launches a temporary builder instance and installs required software and configurations.
2. **Create:** Produces the AMI.
3. **Test:** Launches a test instance and runs your defined validation tests.
4. **Distribute:** Makes the resulting image available in specified AWS Regions or accounts.

## **IV. Important Features**

| Feature           | Purpose                                               |
| ----------------- | ----------------------------------------------------- |
| Automation        | Automatically builds images                           |
| Testing           | Validates image functionality and security            |
| Scheduling        | Builds images weekly, monthly or on defined schedules |
| Updates           | Rebuilds images with updated software and patches     |
| Distribution      | Distributes images across Regions and accounts        |
| Container support | Can also automate container image creation            |

## **V. Cost**

**EC2 Image Builder itself has no additional service charge.**

However, you pay for underlying AWS resources, such as:

- EC2 instances used during building and testing.
- EBS storage.
- AMI snapshots.
- Storage and transfer associated with distribution.

## **VI. Practical Data Engineering Example**

Suppose your company runs Python ETL workloads on EC2.

You need every server to have:

- A consistent Linux environment.
- Python and required libraries.
- AWS CLI.
- Monitoring agents.
- Security updates.

Instead of configuring every EC2 instance manually:

1. Define the configuration in EC2 Image Builder.
2. Automate the AMI creation.
3. Test whether Python and required software work.
4. Distribute the validated AMI.
5. Launch new EC2 instances from that AMI.

## **VII. Important Relationships**

```
EC2 Image Builder → Automates image creation
AMI               → Template for EC2 instances
EC2               → Runs applications
Docker Image      → Template for containers
```

**The key difference:**

- AMI = The machine template.
- EC2 Image Builder = The service that automatically builds, tests and distributes that template.

## **VIII. Memory Card**

- **What:** Automated AMI and container image creation service.
- **Why:** Consistent, secure and repeatable images.
- **Process:** Build → Create → Test → Distribute.
- **Scheduling:** Supports automated recurring builds.
- **Cost:** No additional Image Builder service charge; underlying resources cost money.
- **Remember:** Automates the AMI lifecycle instead of manually maintaining machine images.


---------------

# **EC2 Image Builder**

## **I. What is EC2 Image Builder?**

**EC2 Image Builder automates the creation, customization, testing and distribution of AMIs and container images.**

Instead of manually configuring EC2 instances and creating AMIs, you define the process once and AWS automates it.

## **II. Why do we need it?**

Imagine you manage 50 EC2 instances that all need:

- Linux security updates.
- Python and Java installations.
- Monitoring agents.
- Application dependencies.
- Security configurations.

Manually maintaining these configurations is time-consuming and inconsistent.

**EC2 Image Builder automates this process.**

## **III. How does it work?**

```
EC2 Image Builder
       |
       v
Launch Builder EC2 Instance
       |
       v
Install / Update / Configure Software
       |
       v
Create AMI
       |
       v
Launch Test EC2 Instance
       |
       v
Run Validation Tests
       |
       v
Distribute AMI
       |
       v
Use AMI in Multiple Regions
```

### **Four important stages**

1. **Build:** Launches a temporary builder instance and installs required software and configurations.
2. **Create:** Produces the AMI.
3. **Test:** Launches a test instance and runs your defined validation tests.
4. **Distribute:** Makes the resulting image available in specified AWS Regions or accounts.

## **IV. Important Features**

| Feature           | Purpose                                               |
| ----------------- | ----------------------------------------------------- |
| Automation        | Automatically builds images                           |
| Testing           | Validates image functionality and security            |
| Scheduling        | Builds images weekly, monthly or on defined schedules |
| Updates           | Rebuilds images with updated software and patches     |
| Distribution      | Distributes images across Regions and accounts        |
| Container support | Can also automate container image creation            |

## **V. Cost**

**EC2 Image Builder itself has no additional service charge.**

However, you pay for underlying AWS resources, such as:

- EC2 instances used during building and testing.
- EBS storage.
- AMI snapshots.
- Storage and transfer associated with distribution.

## **VI. Practical Data Engineering Example**

Suppose your company runs Python ETL workloads on EC2.

You need every server to have:

- A consistent Linux environment.
- Python and required libraries.
- AWS CLI.
- Monitoring agents.
- Security updates.

Instead of configuring every EC2 instance manually:

1. Define the configuration in EC2 Image Builder.
2. Automate the AMI creation.
3. Test whether Python and required software work.
4. Distribute the validated AMI.
5. Launch new EC2 instances from that AMI.

## **VII. Important Relationships**

```
EC2 Image Builder → Automates image creation
AMI               → Template for EC2 instances
EC2               → Runs applications
Docker Image      → Template for containers
```

**The key difference:**

- AMI = The machine template.
- EC2 Image Builder = The service that automatically builds, tests and distributes that template.

## **VIII. Memory Card**

- **What:** Automated AMI and container image creation service.
- **Why:** Consistent, secure and repeatable images.
- **Process:** Build → Create → Test → Distribute.
- **Scheduling:** Supports automated recurring builds.
- **Cost:** No additional Image Builder service charge; underlying resources cost money.
- **Remember:** Automates the AMI lifecycle instead of manually maintaining machine images.


------------

# **Why Do We Need EC2 Image Builder If We Can Reuse an AMI?**

You're correct: **You can launch 50 or even 500 EC2 instances from the same AMI without Image Builder.**

The problem isn't creating multiple EC2 instances. The problem is **maintaining and updating the AMI over time.**

## **1. Without EC2 Image Builder**

Imagine you created an AMI containing:

- Linux
- Python
- AWS CLI
- Monitoring tools
- Your application

You launch 50 EC2 instances from it. Everything works.

But after one month:

- Linux security patches are released.
- Python libraries need updates.
- Your application gets a new version.
- Monitoring software needs updating.

Now your original AMI is outdated.

You must manually configure a new EC2 instance, install updates, test everything and create another AMI.

## **2. With EC2 Image Builder**

You define the configuration once.

```
EC2 Image Builder
       |
       v
Launch Temporary Builder Instance
       |
       v
Install Latest Updates + Software
       |
       v
Create New AMI
       |
       v
Launch Test Instance
       |
       v
Validate Everything
       |
       v
Distribute Updated AMI
```

You can schedule this process weekly or trigger it when updates are needed.

## **3. The Actual Benefit**

| Without Image Builder             | With Image Builder      |
| --------------------------------- | ----------------------- |
| Manual configuration              | Automated configuration |
| Manual AMI creation               | Automated AMI creation  |
| Manual testing                    | Automated validation    |
| Manual distribution               | Automated distribution  |
| Difficult to maintain consistency | Repeatable image builds |

## **4. Important Mental Model**

Think of it this way:

- **AMI:** A finished template you can reuse many times.
- **EC2 Image Builder:** An automated factory that keeps producing updated, tested AMIs.

**You don't need Image Builder just to launch multiple EC2 instances. You need it when you want to automate the creation and ongoing maintenance of standardized machine images.**

-----------------

# **EC2 Instance Store**

## **I. What is EC2 Instance Store?**

**EC2 Instance Store is temporary, high-performance storage physically attached to the host server running your EC2 instance.**

Unlike EBS, which is network-attached storage, Instance Store uses locally attached hardware.

## **II. Why do we need it?**

- Extremely high disk I/O performance.
- High read/write throughput.
- Very low storage latency.
- Useful for workloads that need fast temporary storage.

## **III. EBS vs EC2 Instance Store**

| Feature              | EBS                           | Instance Store                     |
| -------------------- | ----------------------------- | ---------------------------------- |
| Storage type         | Network-attached              | Locally attached hardware          |
| Performance          | High                          | Very high for supported instances  |
| Persistence          | Persists independently of EC2 | Temporary                          |
| Stop/start           | Data persists                 | Data is lost                       |
| Instance termination | Can survive termination       | Data is lost                       |
| Use case             | Long-term storage             | Temporary high-performance storage |

## **IV. When should you use it?**

| Problem                               | Storage        | Why                               |
| ------------------------------------- | -------------- | --------------------------------- |
| Need persistent application data      | EBS            | Data survives instance lifecycle  |
| Need temporary processing space       | Instance Store | High performance                  |
| Need caching                          | Instance Store | Fast temporary access             |
| Need temporary ETL intermediate files | Instance Store | Fast read/write operations        |
| Need scratch space                    | Instance Store | No need for long-term persistence |

## **V. Important Characteristics**

1. **Not available on every EC2 instance type:** Only specific instance families support Instance Store.
2. **Ephemeral storage:** Data is lost when the instance is stopped, hibernated or terminated.
3. **Hardware failure:** If the underlying host fails, data can be lost.
4. **Your responsibility:** Replicate or back up any data you cannot afford to lose.
5. **No separate EBS-style volume provisioning:** Storage comes with supported instance types.

One important distinction: An instance reboot normally preserves Instance Store data, but stopping, hibernating or terminating the instance does not.

## **VI. Engineer Mental Model**

```
EC2 Instance
     |
     ├── EBS
     |     → Network drive
     |     → Persistent storage
     |
     └── Instance Store
           → Local physical disk
           → Temporary storage
           → Very high performance
```

Imagine running a large ETL job:

- **EBS:** Store source data and final processed output.
- **Instance Store:** Store temporary intermediate files during processing.

If the EC2 host fails, your intermediate files may disappear, so design the pipeline to recover or regenerate them.

## **VII. Memory Card**

- **What:** Local hardware storage attached to supported EC2 instances.
- **Why:** Extremely high I/O performance.
- **Use when:** Cache, buffers, scratch data and temporary processing.
- **Avoid when:** You need durable storage.
- **Alternative:** EBS for persistent block storage.
- **Remember:** Instance Store = Fast but ephemeral; EBS = Persistent network storage.


---------------------

# **EC2 Instance Store**

## **I. What is EC2 Instance Store?**

**EC2 Instance Store is temporary, high-performance storage physically attached to the host server running your EC2 instance.**

Unlike EBS, which is network-attached storage, Instance Store uses locally attached hardware.

## **II. Why do we need it?**

- Extremely high disk I/O performance.
- High read/write throughput.
- Very low storage latency.
- Useful for workloads that need fast temporary storage.

## **III. EBS vs EC2 Instance Store**

| Feature              | EBS                           | Instance Store                     |
| -------------------- | ----------------------------- | ---------------------------------- |
| Storage type         | Network-attached              | Locally attached hardware          |
| Performance          | High                          | Very high for supported instances  |
| Persistence          | Persists independently of EC2 | Temporary                          |
| Stop/start           | Data persists                 | Data is lost                       |
| Instance termination | Can survive termination       | Data is lost                       |
| Use case             | Long-term storage             | Temporary high-performance storage |

## **IV. When should you use it?**

| Problem                               | Storage        | Why                               |
| ------------------------------------- | -------------- | --------------------------------- |
| Need persistent application data      | EBS            | Data survives instance lifecycle  |
| Need temporary processing space       | Instance Store | High performance                  |
| Need caching                          | Instance Store | Fast temporary access             |
| Need temporary ETL intermediate files | Instance Store | Fast read/write operations        |
| Need scratch space                    | Instance Store | No need for long-term persistence |

## **V. Important Characteristics**

1. **Not available on every EC2 instance type:** Only specific instance families support Instance Store.
2. **Ephemeral storage:** Data is lost when the instance is stopped, hibernated or terminated.
3. **Hardware failure:** If the underlying host fails, data can be lost.
4. **Your responsibility:** Replicate or back up any data you cannot afford to lose.
5. **No separate EBS-style volume provisioning:** Storage comes with supported instance types.

One important distinction: An instance reboot normally preserves Instance Store data, but stopping, hibernating or terminating the instance does not.

## **VI. Engineer Mental Model**

```
EC2 Instance
     |
     ├── EBS
     |     → Network drive
     |     → Persistent storage
     |
     └── Instance Store
           → Local physical disk
           → Temporary storage
           → Very high performance
```

Imagine running a large ETL job:

- **EBS:** Store source data and final processed output.
- **Instance Store:** Store temporary intermediate files during processing.

If the EC2 host fails, your intermediate files may disappear, so design the pipeline to recover or regenerate them.

## **VII. Memory Card**

- **What:** Local hardware storage attached to supported EC2 instances.
- **Why:** Extremely high I/O performance.
- **Use when:** Cache, buffers, scratch data and temporary processing.
- **Avoid when:** You need durable storage.
- **Alternative:** EBS for persistent block storage.
- **Remember:** Instance Store = Fast but ephemeral; EBS = Persistent network storage.

--------------

# **EC2 Instance Store: Backup, Data Movement, and How Caching Actually Works**

Your understanding is correct: **Instance Store is tied to the physical EC2 host and is not a portable storage volume like EBS.** But you can copy data out of it before the instance or host is lost.

## **1. Can Instance Store data be backed up?**

Yes, but **AWS does not automatically back it up**.

Your application or a backup process must copy important data to durable storage:

```
Instance Store → S3
Instance Store → EBS
Instance Store → Another EC2 instance / storage system
```

For example:

- Your application writes temporary files to Instance Store.
- A background process periodically copies important files to S3.
- If the EC2 host fails, you can recover those copied files.

**Important:** This is a copy operation, not an Instance Store snapshot. EBS snapshots and AMIs do not preserve the contents of Instance Store volumes.

## **2. How does data actually enter the cache?**

This is the important distinction: **Instance Store is storage, not a caching service.** It does not automatically decide what data should be cached.

Your application determines that.

### **Example A: Application-level file cache**

Suppose your application frequently reads a 2 GB file from S3.

```
1. Application requests a file
          ↓
2. Check local Instance Store
          ↓
3. File exists? 
      ↙       ↘
    Yes        No
     ↓          ↓
 Read locally  Download from S3
                ↓
             Store in Instance Store
                ↓
             Read locally
```

Your application implements this logic:

- Check whether the file is already cached.
- If not, download it from S3.
- Store it in Instance Store.
- Reuse it for subsequent requests.

This is called a **cache-aside pattern**.

### **Example B: Redis cache**

Here, Redis is a caching engine. Your application communicates with Redis using a Redis client/library.

```
Application
     ↓
Redis client
     ↓
Redis cache
     ↓ Cache miss
Database / S3 / API
```

Your application decides what data to cache and when to retrieve it.

However, there is an important distinction:

| Technology         | What it provides                                           |
| ------------------ | ---------------------------------------------------------- |
| EC2 Instance Store | Fast local block storage                                   |
| Redis              | In-memory key-value caching engine                         |
| Amazon ElastiCache | AWS-managed Redis OSS / Valkey / Memcached caching service |

Redis can run on EC2 and use its available memory. Instance Store is disk storage; it is not automatically Redis.

### **3. Is this AWS-managed or application-managed?**

| Responsibility                    | Who handles it?                             |
| --------------------------------- | ------------------------------------------- |
| Providing Instance Store hardware | AWS                                         |
| Making the disk available to EC2  | AWS                                         |
| Deciding what data to cache       | Your application                            |
| Moving data into the cache        | Your application or configured data process |
| Deciding when cached data expires | Your application/cache logic                |
| Backing up important data         | Your backup process                         |

If you use **Amazon ElastiCache**, AWS manages much more of the caching infrastructure, but your application still decides when to read and write cached data. ElastiCache also supports managed backups for supported engines.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon ElastiCache+1



## **4. The important architectural distinction**

**Instance Store caching**

```
Application → Local disk cache
```

You manage the caching logic and data movement.

**Redis / ElastiCache**

```
Application → Redis client → Cache
```

Redis provides the caching engine; ElastiCache manages much of its infrastructure.

**Remember:** A cache is not automatically populated just because storage exists. Something must decide which data is worth caching and move it there.

AWS documentation: [Instance Store data persistence](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html?utm_source=chatgpt.com) · [How ElastiCache works](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.corecomponents.html?utm_source=chatgpt.com).


------------------

# **How Does Data Actually Get Into a Cache Like Redis or Instance Store?**

**Short answer: Your application usually manages the caching logic. Redis and Instance Store do not automatically know what data your application frequently accesses.**

### **Example: Your application requests customer data**

1. User requests customer `101`.
2. Your application checks Redis: `Is customer 101 already cached?`
3. If found, Redis returns the data (**cache hit**).
4. If not found, your application fetches it from the database.
5. Your application stores the result in Redis with an optional expiration time (TTL).
6. The next request can retrieve it directly from Redis.

```
User Request
     ↓
Application
     ↓
Check Redis Cache
     |
     ├── Found → Return cached data
     |
     └── Not found
              ↓
         Fetch from Database
              ↓
         Store in Redis
              ↓
         Return data
```

### **Who manages what?**

| Component        | Responsibility                                                               |
| ---------------- | ---------------------------------------------------------------------------- |
| Application code | Decides what to cache, when to read/write, and when to invalidate it         |
| Redis            | Stores and retrieves cached data; supports expiration and eviction policies  |
| AWS ElastiCache  | Manages Redis infrastructure, availability, maintenance, etc.                |
| Instance Store   | Provides local temporary storage; your application must decide how to use it |

### **Does Redis automatically cache frequently accessed data?**

**Not by default.** Redis is a data store, not an automatic application-aware caching layer.

Redis can automatically evict keys according to configured policies when memory limits are reached, but that is different from deciding which database records should be cached.

### **What about EC2 Instance Store?**

Exactly the same principle regarding application logic:

- Your application writes temporary files or intermediate data to the instance-store disk.
- Your application reads those files when needed.
- AWS provides the local storage hardware; it does not automatically decide what application data belongs there.

**Remember:**

- **Redis:** Application decides what to cache; Redis stores it.
- **Instance Store:** Application decides what temporary data to write; local disk stores it.
- **AWS manages infrastructure, not your application's caching decisions.**

----------------

# **How an Application Uses EC2 Instance Store as a Cache**

**Yes. Your application must be designed to use the cache.** AWS provides the storage, but your application decides what to store and retrieve.

Let's use a simple production-style example: an API that returns a patient's health profile.

## **1. Without caching**

Every request goes to the database:

```
User → API Application → Database → Return result
```

If 1,000 users request the same profile, the database may execute the same query repeatedly.

## **2. With caching**

The application checks a cache before querying the database:

```
User → API Application → Cache
                            |
                       Cache hit?
                       /       \
                     Yes        No
                      |          |
                 Return data   Database
                                  |
                              Save in cache
                                  |
                              Return data
```

The application code explicitly implements this behaviour.

## **3. Actual application code using Redis**

Here is a simplified Python example using the **cache-aside pattern**.

The database function is a placeholder for your actual database query.

```
import jsonimport rediscache = redis.Redis(    host="your-elasticache-endpoint",    port=6379,    decode_responses=True)def get_patient(patient_id):    # 1. Check cache first    cached = cache.get(f"patient:{patient_id}")    if cached:        print("Cache hit")        return json.loads(cached)    # 2. Cache miss: fetch from database    print("Cache miss")    patient = database_get_patient(patient_id)    # 3. Save result in Redis for 5 minutes    cache.setex(        f"patient:{patient_id}",        300,        json.dumps(patient)    )    return patient
```

That's the essential logic.

- `cache.get()` checks whether the data exists.
- `database_get_patient()` fetches it if missing.
- `cache.setex()` stores it for 300 seconds.
- The next request can retrieve it from Redis without querying the database.

## **4. But how does this work with EC2 Instance Store?**

Here's the important distinction:

| Redis / ElastiCache                    | EC2 Instance Store                   |
| -------------------------------------- | ------------------------------------ |
| Separate cache service                 | Local disk attached to EC2 host      |
| Application connects to Redis          | Application reads/writes local files |
| Uses Redis commands                    | Uses normal filesystem operations    |
| AWS manages ElastiCache infrastructure | AWS provides the local storage       |

For Instance Store, your application could write temporary cached data to a mounted directory:

```
import jsonfrom pathlib import PathCACHE_DIR = Path("/mnt/instance-store/cache")CACHE_DIR.mkdir(parents=True, exist_ok=True)def cache_patient(patient_id, patient_data):    file = CACHE_DIR / f"{patient_id}.json"    file.write_text(json.dumps(patient_data))def get_cached_patient(patient_id):    file = CACHE_DIR / f"{patient_id}.json"    if file.exists():        return json.loads(file.read_text())    return None
```

This is a simplified illustration, not a complete production cache implementation. Production code also needs expiration, invalidation, safe concurrent writes and error handling.

## **5. Does this require AWS-specific application code?**

**No. That's the important takeaway.**

Your application uses standard programming interfaces:

- Redis client library to communicate with Redis.
- Filesystem operations to use Instance Store.
- Database drivers to communicate with databases.

AWS provides the infrastructure and connection details. Your application implements the logic.

One important production consideration: if you run five EC2 instances, each has its own Instance Store. Their local caches are separate. Redis/ElastiCache can provide a shared cache accessible to all five.

**Engineer mental model:**

```
Application code = Caching decisions
Redis            = Shared cache
Instance Store   = Local temporary disk
EC2              = Compute running your application
AWS              = Underlying infrastructure
```

**When choosing:** Use Redis/ElastiCache when multiple application instances need shared cached data. Use Instance Store for fast, disposable, local files or intermediate processing data.


------------------

# **EC2 Instance Store: Why It Exists and How Applications Use It**

The problem Instance Store solves is **the need for very fast, directly attached temporary storage without using a network-attached storage volume like EBS.**

Think of an application processing a 100 GB dataset:

- It downloads or reads source data.
- It creates temporary files, intermediate results and processing buffers.
- It repeatedly reads and writes those files.
- Once processing finishes, it saves the final output to durable storage such as S3.

You don't necessarily need permanent storage for all those intermediate files. You need fast local storage that can be discarded and recreated.

That's the main use case for Instance Store.

## **1. A practical data engineering example**

Imagine a Python ETL application running on an EC2 instance:

```
S3 (Source files)
       ↓
Python ETL application
       ↓
Instance Store
(Temporary files / intermediate data)
       ↓
Python transforms the data
       ↓
S3 (Final output)
```

Why use Instance Store?

- Fast local reads and writes.
- Useful for large temporary datasets.
- Avoids repeatedly transferring intermediate data over the network.
- No need for those temporary files to survive instance termination.

If the instance fails, you can recreate the temporary data from S3.

## **2. How does your application decide what to write?**

The application developer decides based on the workload.

For example, suppose your ETL job processes a large CSV file.

```
from pathlib import Path# Instance Store has already been mounted hereTEMP_DIR = Path("/mnt/instance-store")# Read source data from S3download_from_s3("raw/customers.csv", TEMP_DIR / "input.csv")# Process locallyprocess_csv(    input_file=TEMP_DIR / "input.csv",    output_file=TEMP_DIR / "processed.csv")# Upload final output to durable storageupload_to_s3(TEMP_DIR / "processed.csv", "processed/customers.csv")
```

Notice something important: **there is no special AWS Instance Store API in this code.**

The application simply reads and writes files using normal filesystem operations.

## **3. Does any filesystem read/write operation work?**

Yes, provided the storage is correctly configured and mounted.

The setup looks like this:

```
EC2 instance launched with Instance Store
                 ↓
         Physical disk available
                 ↓
         Format and mount disk
                 ↓
       /mnt/instance-store
                 ↓
          Python application
                 ↓
       Normal file read/write
```

Your application doesn't need to know that the disk is physically attached to AWS hardware.

It only needs the correct filesystem path.

AWS requires the volume to be initialized and mounted before you use it.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud+1



## **4. Is it AWS-dependent or vendor-independent?**

**Both, depending on which layer you're talking about.**

| Layer                              | Vendor independent? |
| ---------------------------------- | ------------------- |
| Python file read/write operations  | Yes                 |
| Filesystem paths and file handling | Mostly              |
| Physical local disk provisioning   | No                  |
| Mounting and disk initialization   | Platform-dependent  |
| Storage lifecycle and durability   | Platform-dependent  |

For example, you could run essentially the same Python code on:

- AWS EC2 Instance Store
- Azure temporary disk
- Google Cloud Local SSD
- A physical server's local SSD

You would configure the storage differently, but the application code could remain largely unchanged.

## **5. Why not just use EBS or S3?**

| Storage        | Best suited for                                 |
| -------------- | ----------------------------------------------- |
| Instance Store | Very fast, temporary local processing           |
| EBS            | Persistent block storage attached to EC2        |
| S3             | Durable object storage and data lakes           |
| EFS            | Shared filesystem across multiple EC2 instances |

Instance Store is not the only way to solve temporary storage requirements. Its advantage is local storage performance and low latency, particularly for workloads that can tolerate losing temporary data.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud+2



## **6. The engineer's mental model**

Remember these three things:

1. **AWS provisions the hardware:** Only certain EC2 instance types offer Instance Store.
2. **You configure the filesystem:** Initialize and mount it to a directory.
3. **Your application uses it:** Normal file operations determine what gets written and read.

One critical warning: Instance Store data survives a normal reboot, but is lost if the instance stops, hibernates or terminates, or the underlying storage fails. Never use it as the only copy of important data.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud+1



**My recommendation as a Data Engineer:** Remember Instance Store primarily as a high-performance scratch disk for ETL, Spark intermediate data, temporary files, buffers and disposable processing workloads. You don't need to modify your application to use an AWS-specific API; you need to configure its storage path correctly.


----------------

# **EBS vs RAM vs S3 vs EFS**

**No. EBS is NOT RAM.** They serve completely different purposes.

| Component          | What it is                                                               | Mental model                              |
| ------------------ | ------------------------------------------------------------------------ | ----------------------------------------- |
| **RAM**            | Temporary working memory used by running applications                    | Workspace                                 |
| **EBS**            | Persistent block storage attached to EC2                                 | Hard drive / SSD                          |
| **Instance Store** | Fast, temporary local disk                                               | Temporary high-speed drive                |
| **S3**             | Durable object storage accessible across services                        | Centralized object repository / data lake |
| **EFS**            | Shared, elastic network file system accessible by multiple EC2 instances | Shared network drive                      |

### **How they fit together**

```
          EC2 Instance
               |
       ┌───────┼────────┐
       ↓       ↓        ↓
      RAM     EBS    Instance Store
    Working  Durable  Temporary
    Memory   Disk     Local Disk

               |
               ↓
              S3
       Central Object Storage

               |
               ↓
              EFS
       Shared File System
```

**The key differences:**

- RAM = Fastest working memory, volatile.
- EBS = Persistent disk for an individual EC2 workload.
- Instance Store = Local, high-performance but ephemeral disk.
- S3 = Object storage, not a mounted block device.
- EFS = Shared filesystem that multiple EC2 instances can access.

**Remember:** EBS is closer to your computer's SSD, NOT its RAM.

-------------------

# **S3 vs EFS: Object Storage vs File System**

Yes, **multiple EC2 instances can access the same S3 bucket**, just as multiple EC2 instances can access EFS.

The difference is **how they interact with the data.**

| S3 (Object Storage)                      | EFS (File Storage)                   |
| ---------------------------------------- | ------------------------------------ |
| Stores objects (files + metadata)        | Stores files in directories/folders  |
| Access through APIs/SDKs or HTTP         | Access through filesystem operations |
| No native file-system mounting semantics | Mountable as a shared filesystem     |
| Great for data lakes, backups, images    | Great for shared application files   |
| Access objects by bucket + key           | Access files by directory + path     |

### **Simple example**

**S3:**

```
s3.get_object(    Bucket="my-bucket",    Key="customers/data.csv")
```

**EFS:**

```
with open("/mnt/efs/customers/data.csv") as file:    data = file.read()
```

### **What's the fundamental difference?**

Think about your laptop:

- **EFS:** Like a shared network drive. You open, edit, create and delete files using normal filesystem operations.
- **S3:** Like an online object repository. You upload, download and retrieve objects using object-storage APIs.

**Remember:**

S3 = Shared object storage for data.

EFS = Shared filesystem for applications.

Both can be accessed by multiple EC2 instances, but they offer different storage interfaces and behaviours.


---------------

No. The distinction is **not the type of file**. Both EFS and S3 can store CSVs, images, videos, ZIPs, etc.

The difference is how your application uses and manages those files.

| Requirement                                                                         | Choose  |
| ----------------------------------------------------------------------------------- | ------- |
| Read/write files using normal filesystem operations                                 | **EFS** |
| Shared directories and file paths across EC2 instances                              | **EFS** |
| Store large datasets, images, videos, backups                                       | **S3**  |
| Data lake / analytics storage                                                       | **S3**  |
| Access objects through APIs and HTTP                                                | **S3**  |
| Need filesystem semantics such as directories, file permissions and file operations | **EFS** |

**Example:**

- A web application where multiple EC2 instances need to access and update the same uploaded files → EFS.
- A website storing millions of user images and videos → S3.

**Remember:**

- EFS = Shared filesystem.
- S3 = Scalable object repository.

The core difference is the **storage interface and access behaviour, not the file format.**

---------------

# **Amazon EFS (Elastic File System) — What It Is and When to Use It**

## **I. 🧠 WHAT IS IT?**

**Amazon EFS** is a fully managed, elastic, shared network file system (NFS) that multiple EC2 instances can mount and access simultaneously.

Unlike EBS, it is not tied to one EC2 instance or one Availability Zone.

## **II. 🎯 WHY?**

It solves the problem of **sharing the same files across multiple compute instances** without manually copying or synchronizing files between them.

Example: Multiple EC2 instances running a web application need access to the same uploaded documents.

## **III. 🏗️ WHERE DOES IT FIT?**

```
EC2 (AZ-a) ──┐
EC2 (AZ-b) ──┼──→ EFS (Shared File System)
EC2 (AZ-c) ──┘
```

- EFS is network storage, not local storage.
- Instances mount EFS using mount targets.
- Multiple instances can read and write to the same filesystem.
- EFS is designed primarily for Linux workloads using NFS.

## **IV. 📍 WHEN DO I USE IT?**

- Multiple EC2 instances need shared application files → **EFS**.
- Web servers need access to the same uploaded documents → **EFS**.
- Applications running across multiple AZs need a common filesystem → **EFS Regional**.

## **V. 🚫 ALTERNATIVES**

| Storage | Key difference                                                                 |
| ------- | ------------------------------------------------------------------------------ |
| EBS     | Block storage, normally attached to one EC2 instance, AZ-specific              |
| EFS     | Shared network filesystem, concurrently accessible by multiple instances       |
| S3      | Object storage, accessed through APIs rather than normal filesystem operations |

**The key difference between EBS and EFS:** EBS provides an individual disk; EFS provides a shared filesystem.

## **VI. 🔗 IMPORTANT RELATIONSHIPS**

```
EC2 instances
     ↓ mount
EFS Mount Targets
     ↓
Shared EFS File System
```

- Mount targets provide network access to EFS.
- Security Groups control network access.
- NFS uses TCP port **2049**.
- EFS Regional can be accessed across multiple AZs in the same Region.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

  Amazon Elastic File System+2



## **VII. ⚠️ COMMON PROBLEMS**

| Problem           | Likely cause           | First check                     |
| ----------------- | ---------------------- | ------------------------------- |
| Cannot mount EFS  | Network/security group | TCP 2049                        |
| Permission denied | NFS file permissions   | Linux ownership and permissions |
| Slow access       | Network or workload    | Throughput and performance mode |
| Cannot access EFS | Incorrect mount target | VPC, subnet and AZ              |

## **VIII. ⚖️ KEY TRADE-OFFS**

1. **Shared access:** Multiple instances can work with the same files, but network storage introduces network dependency.
2. **Elastic capacity:** No need to provision a fixed disk size upfront; pay for stored data and applicable access/throughput charges.
3. **Cost optimization:** EFS IA reduces storage cost for infrequently accessed files, but has retrieval charges.

### **EFS Storage Classes**

| Class                      | Purpose                        |
| -------------------------- | ------------------------------ |
| EFS Standard               | Frequently accessed files      |
| EFS Infrequent Access (IA) | Less frequently accessed files |
| EFS Archive                | Rarely accessed files          |

**Important correction to the lecture:** EFS lifecycle management can automatically move files into IA. However, moving files back to Standard when accessed requires configuring the transition-to-Standard policy. It is not automatic by default.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic File System+1



Also, the lecture's gp2 price comparison is not a reliable current pricing rule. EFS and EBS have different pricing models and should be compared using current regional pricing.

## **IX. 🧑‍💻 ENGINEER MENTAL MODEL**

EFS is essentially a managed shared network drive for your applications. Its biggest advantage is allowing multiple compute instances across AZs to access the same filesystem without maintaining separate copies. Its main trade-off is network dependency and potentially higher cost than individual block storage.

## **X. 📝 MEMORY CARD**

- **What:** Managed, elastic network file system.
- **Why:** Share files across multiple EC2 instances.
- **Use when:** Multiple instances need common filesystem access.
- **Avoid when:** You need local temporary storage or object storage.
- **Remember:** EBS = individual disk; EFS = shared filesystem; S3 = object storage.

**Official AWS documentation:** [Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html?utm_source=chatgpt.com) · [EFS Lifecycle Management](https://docs.aws.amazon.com/efs/latest/ug/lifecycle-management-efs.html?utm_source=chatgpt.com)


---------------

# **EBS Volumes Across AWS Regions: Snapshot Copy vs Synchronization**

You're right. I focused on the general EBS/EFS comparison and didn't preserve an important point from the lecture.

The notes must explicitly include this workflow:

```
EC2 Instance A (Region 1)
        |
        | Attached EBS Volume
        v
Create EBS Snapshot
        |
        v
Copy Snapshot to Region 2
        |
        v
Create a New EBS Volume in Region 2
        |
        v
Attach it to EC2 Instance B
```

**Important distinction:**

- An EBS volume is Availability Zone-specific. You cannot directly attach the same volume to an instance in another AZ or Region.
- A snapshot can be copied to another AZ/Region and used to create a new EBS volume there.
- The new volume is restored from the snapshot's point-in-time state.
- **This is a copy, not live synchronization.** Changes made to the original volume after the snapshot are not automatically reflected in the copied volume.


-------------------

# **EFS Infrequent Access (EFS-IA): What is it and how does lifecycle management work?**

## **I. 🧠 WHAT IS IT?**

**EFS Infrequent Access (EFS-IA)** is a lower-cost EFS storage class designed for files that are accessed less frequently.

- EFS Standard: for frequently accessed files.
- EFS-IA: for files that are not accessed regularly.
- AWS advertises up to **92% lower storage costs** compared with EFS Standard.

## **II. 🎯 WHY DO WE NEED IT?**

You may have files that must remain available but are rarely read, such as:

- Old reports.
- Historical records.
- Archived application files.
- Older datasets.

Keeping every file in EFS Standard can increase storage costs unnecessarily. EFS-IA helps reduce those costs.

## **III. ⚙️ HOW DOES IT WORK?**

EFS uses a **lifecycle policy** to automatically move files between storage classes based on how long it has been since they were last accessed.

Example from the lecture:

1. You have four files in EFS Standard.
2. One file has not been accessed for 60 days.
3. You configure a lifecycle policy to move files to EFS-IA after 60 days without access.
4. EFS automatically moves that file to EFS-IA.
5. The file remains accessible through the same filesystem path.

```
EFS Standard
  ├── File A (frequently accessed)
  ├── File B (frequently accessed)
  ├── File C (frequently accessed)
  └── File D (not accessed for 60 days)
                    |
                    | Lifecycle policy
                    v
                 EFS-IA
```

## **IV. 🔄 WHAT HAPPENS WHEN YOU ACCESS AN EFS-IA FILE AGAIN?**

**Instructor's explanation:** The file moves back to EFS Standard because it is being accessed more frequently.

**Important AWS documentation correction:** This is not automatic by default.

- You must configure the **Transition into Standard** lifecycle policy to `On first access`.
- By default, files remain in EFS-IA even after they are accessed.
- Applications continue accessing files through the same EFS filesystem path; they do not need to know which storage class holds the file.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

  Amazon Elastic File System+1



## **V. ⚠️ IMPORTANT POINTS**

| Point               | What to remember                               |
| ------------------- | ---------------------------------------------- |
| Automatic movement  | EFS moves files based on lifecycle policies    |
| Access tracking     | Based on time since the file was last accessed |
| Application changes | No application code changes needed             |
| Storage cost        | IA storage is cheaper                          |
| Access cost         | IA has separate data access charges            |
| Return to Standard  | Requires an explicitly configured policy       |

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic File System+1

## **VI. 🧑‍💻 ENGINEER MENTAL MODEL**

Think of EFS-IA as a cheaper storage tier inside the same shared filesystem.

Your application continues using the same file path. EFS manages the storage-class transition behind the scenes according to your lifecycle policy.

**Key distinction:** Lower storage cost does not mean every access is free. Consider both storage and access charges.

## **VII. 📝 MEMORY CARD**

- **What:** Lower-cost EFS storage for infrequently accessed files.
- **Why:** Reduce storage costs for files that are rarely used.
- **How:** Lifecycle policies automatically move files based on last access.
- **Return to Standard:** Configure `On first access`; it is not the default.
- **Remember:** Same filesystem access, different storage cost.

Official AWS documentation: [EFS lifecycle management](https://docs.aws.amazon.com/efs/latest/ug/lifecycle-management-efs.html?utm_source=chatgpt.com) and [Configuring lifecycle policies](https://docs.aws.amazon.com/efs/latest/ug/enable-lifecycle-management.html?utm_source=chatgpt.com).

-------------------

# **Shared Responsibility Model for EC2 Storage: AWS vs Customer**

## **I. 🧠 WHAT IS IT?**

The **Shared Responsibility Model** defines which storage-related security and operational tasks AWS manages and which tasks you, as the customer, must manage.

**Core distinction:** AWS is responsible for the underlying storage infrastructure; you are responsible for protecting and managing the data you put into it.

## **II. 🏗️ AWS RESPONSIBILITIES**

AWS is responsible for:

1. **Physical infrastructure:** Maintaining and securing the data centres, servers and storage hardware.
2. **Storage replication and infrastructure resilience:** Managing the underlying replication and redundancy provided by the storage service.
3. **Hardware replacement:** Replacing faulty EBS/EFS infrastructure when hardware fails.
4. **Infrastructure security:** Protecting the storage infrastructure and restricting AWS personnel access to customer data through AWS security controls.

The instructor's example: if underlying storage hardware fails, AWS handles the infrastructure failure so that customers are not expected to replace or repair that hardware themselves.

## **III. CUSTOMER RESPONSIBILITIES**

As the customer, you are responsible for:

1. **Backups and snapshots:** Decide when and how often to back up EBS/EFS data. AWS providing resilient storage does not replace your backup strategy.
2. **Data encryption:** Configure encryption to protect sensitive data, including choosing and managing KMS keys where applicable.
3. **Data management:** You are responsible for the actual data stored on the volumes, including its contents, classification and access requirements.
4. **Instance Store risks:** Understand that Instance Store is temporary and ensure important data is backed up elsewhere.

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Well-Architected Framework+2

## **IV. ⚠️ IMPORTANT: INSTANCE STORE RISK**

Unlike persistent EBS storage, Instance Store data can be lost when:

- The EC2 instance is stopped.
- The EC2 instance is terminated.
- The underlying host hardware fails.

Therefore, never use Instance Store as the only location for important data.

**Example:**

```
EC2 Instance
    |
    v
Instance Store (temporary data)
    |
    | Important data
    v
S3 / EBS / EFS (persistent storage)
```

For important data, arrange backups or copy it to persistent storage.

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud+1

## **V. ⚖️ IMPORTANT DISTINCTION**

**AWS storage replication ≠ Customer backups.**

- AWS handles the underlying infrastructure redundancy and hardware maintenance promised by the storage service.
- You handle backup schedules, snapshots, recovery requirements and data protection strategy.

For example, EBS replication within its Availability Zone helps protect against hardware failure, but it does not protect you from accidentally deleting data. Snapshots provide a separate recovery mechanism.

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EBS+1

## **VI. 📝 MEMORY CARD**

| AWS responsibility                                 | Customer responsibility                      |
| -------------------------------------------------- | -------------------------------------------- |
| Physical infrastructure                            | Data and its contents                        |
| Underlying storage redundancy                      | Backup and snapshot strategy                 |
| Faulty hardware replacement                        | Encryption configuration                     |
| Infrastructure security                            | Data access and protection                   |
| Protecting infrastructure from unauthorized access | Understanding Instance Store data-loss risks |

**Exam mental model:**

- **AWS:** Security *of* the cloud.
- **Customer:** Security *in* the cloud.

**Remember:** AWS protects the storage infrastructure. You protect your data and decide how to recover it.

---------------------

# **Amazon FSx: Managed Third-Party File Systems on AWS**

## **I. 🧠 WHAT IS AMAZON FSx?**

**Amazon FSx** is a fully managed AWS service that provides specialised, high-performance file systems built on popular third-party technologies.

Use FSx when EFS or S3 does not provide the specific file-system capabilities or performance your workload needs.

The lecture focuses on two important offerings:

1. **FSx for Windows File Server**
2. **FSx for Lustre**

The instructor also mentions **FSx for NetApp ONTAP**.

## **II. 🎯 WHY DO WE NEED FSx?**

Different workloads need different file-system technologies.

- Windows applications may depend on Windows file-sharing protocols and permissions.
- High Performance Computing (HPC) workloads may need extremely high throughput, millions of I/O operations and low latency.

FSx provides these specialised file systems without requiring you to manage the underlying file-server infrastructure yourself.

## **III. 🏗️ FSx FOR WINDOWS FILE SERVER**

**What:** A fully managed, reliable and scalable Windows-native shared file system.

**Where it fits:** Windows-based environments that need shared file storage.

Key points from the lecture:

- Designed primarily for Windows workloads.
- Supports **SMB (Server Message Block)**, the Windows file-sharing protocol.
- Supports **NTFS (Windows file-system format and permissions)**.
- Windows EC2 instances can mount and access the shared file system.
- On-premises Windows clients can also access it over a suitable network connection.
- Integrates with **Microsoft Active Directory** for user authentication and access control.
- Can be deployed across two Availability Zones for high availability.

Conceptual architecture

```
On-premises Windows Clients ──┐
                              |
                              v
                       FSx for Windows
                         File Server
                              ^
                              |
                    Windows EC2 Instances
```

**Practical example:**

A company has Windows applications running on multiple EC2 instances. Instead of maintaining separate copies of shared files, the instances access a common FSx Windows file system.

## **IV. 🏗️ FSx FOR LUSTRE**

**What:** A fully managed, high-performance file system designed for compute-intensive workloads, especially **High Performance Computing (HPC)**.

**Where it fits:** High-speed shared storage for large-scale data processing.

### **Why Lustre?**

Lustre is commonly associated with Linux-based computing clusters.

The instructor's memory trick:

\- Linux + Cluster = Lustre.

### **Typical use cases**

- Machine Learning
- Data analytics
- Video processing
- Financial modelling
- High Performance Computing

### **Performance characteristics mentioned in the lecture**

The instructor highlights:

- Hundreds of GB/s throughput.
- Millions of I/O operations per second (IOPS).
- Sub-millisecond latency.

These are workload/configuration-dependent capabilities, not guaranteed performance for every FSx file system. Current AWS documentation describes configurations reaching multiple TB/s throughput.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

FSx for Lustre+1



### **How does FSx for Lustre work with S3?**

This is an important relationship for Data Engineers.

```
             Amazon S3
          (Durable Storage)
                 |
                 | Data integration
                 v
          FSx for Lustre
        (High-performance
          file system)
                 |
                 v
         Compute Instances
       (HPC / ML / Analytics)
```

- S3 can store the original datasets.
- FSx for Lustre provides a high-performance file-system interface to process those datasets.
- Compute instances access files through Lustre.
- Processed data can be written back to S3.

**Important:** FSx for Lustre does not simply turn S3 into a permanently synchronised filesystem. Data repository associations and import/export tasks control how data moves between them.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

FSx for Lustre+1



It can also connect to on-premises environments, allowing organisations to move compute-intensive workloads into AWS.

## **V. 🚫 FSx vs EFS vs S3**

| Service     | Main purpose                 | Best use                        |
| ----------- | ---------------------------- | ------------------------------- |
| S3          | Object storage               | Data lakes, backups, datasets   |
| EFS         | Shared network file system   | General Linux file sharing      |
| FSx Windows | Windows-native file system   | Windows applications, SMB, NTFS |
| FSx Lustre  | High-performance file system | HPC, ML, analytics              |

**The key difference is:** FSx provides specialised file-system technologies for workloads that need capabilities beyond general-purpose shared storage.

## **VI. 🔗 OTHER FSx OFFERINGS**

The instructor mentions FSx for NetApp ONTAP.

One important update: AWS currently offers **four FSx file-system types**, not three:

| Offering                    | Remember it for                                         |
| --------------------------- | ------------------------------------------------------- |
| FSx for Windows File Server | Windows, SMB, NTFS                                      |
| FSx for Lustre              | HPC, high-performance computing                         |
| FSx for NetApp ONTAP        | NetApp workloads and enterprise shared storage          |
| FSx for OpenZFS             | OpenZFS-based workloads and Linux file-server migration |

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

docs.aws.amazon.com+2

## **VII. 🧑‍💻 ENGINEER MENTAL MODEL**

Think of FSx as **AWS managing specialised file-system technology for you**.

- Need Windows-native shared storage? → FSx for Windows.
- Need extremely fast storage for HPC/ML processing? → FSx for Lustre.
- Need NetApp or OpenZFS compatibility? → Their respective FSx offerings.

For Data Engineering, the most important relationship to remember from this lecture is:

**S3 = durable dataset storage; FSx for Lustre = high-performance file-system access for processing those datasets.**

## **VIII. 📝 MEMORY CARD**

- **What:** Managed service for specialised file systems.
- **Why:** Provides file-system capabilities and performance for specific workloads.
- **Windows:** SMB + NTFS + Active Directory.
- **Lustre:** HPC + ML + analytics + video processing.
- **Remember:** FSx for Lustre can integrate with S3 for high-performance data processing.

**Official AWS documentation:**

- [Amazon FSx overview](https://docs.aws.amazon.com/fsx/?utm_source=chatgpt.com)
- [FSx for Windows](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html?utm_source=chatgpt.com)
- [FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html?utm_source=chatgpt.com)

---------------

# **When should I use S3, EFS, FSx for Lustre, or FSx for Windows?**

Let's build this from first principles.

**Don't start by asking which AWS storage service is best. Start by asking: How does my application need to access the data?**

There are three fundamental ways to think about storage:

1. **Object access:** Store and retrieve complete objects using keys and APIs.
2. **File access:** Work with files and directories using normal filesystem operations.
3. **Specialised file access:** Use a particular file-system technology because the workload needs specific compatibility or performance.

## **1. Start with the simplest question**

**What kind of access does my workload need?**

**A. Store and retrieve objects**

Need durable storage for datasets, images, videos, backups, logs, ZIP files?

→ **Amazon S3**

**B. Need a shared filesystem?**

Applications need directories, file paths, normal read/write operations?

→ **Amazon EFS** for general-purpose Linux/NFS workloads.

**C. Need a specialised filesystem?**

→ Choose the FSx offering based on the specific requirement.

## **2. Now branch based on the requirement**

Once you know you need a filesystem, ask these questions:

```
                 NEED A FILESYSTEM?
                        |
             +----------+----------+
             |                     |
       General-purpose       Specialised needs
       shared file access          |
             |              +------+------+
             |              |             |
            EFS          Windows?      HPC / extreme
             |              |          parallel I/O?
       Linux + NFS           |             |
                        FSx Windows    FSx Lustre
```

### **Branch A: General-purpose shared file access → EFS**

Choose EFS when:

- Multiple EC2 instances need access to the same files.
- You need normal directory and file operations.
- Your applications use Linux and NFS.
- You want an elastic, managed shared filesystem without managing a file server.

**Example:** Multiple Linux EC2 instances need to read and write shared application files.

### **Branch B: Windows-native compatibility → FSx for Windows**

Ask: Does my application depend on Windows file-server functionality?

Choose FSx for Windows when you need:

- SMB file sharing.
- NTFS permissions and features.
- Microsoft Active Directory integration.
- Compatibility with existing Windows applications.

**Example:** A company migrates its existing Windows application and wants to retain its Windows file-sharing environment.

The reason isn't simply that Windows needs more performance. It's that Windows applications expect Windows-native file-system protocols and behaviour.

### **Branch C: Extremely high-performance parallel processing → FSx for Lustre**

Ask: Do many compute nodes need to process huge datasets simultaneously, with very high throughput and low latency?

Choose FSx for Lustre when:

- You have HPC workloads.
- Many compute nodes access data in parallel.
- You need very high throughput and IOPS.
- You're running demanding ML, analytics, video processing or financial modelling workloads.

**Example:** 100 compute nodes processing different parts of a massive dataset simultaneously.

This is not just a faster general-purpose EFS. Lustre is a specialised parallel filesystem designed for demanding workloads.

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Decision Guides+2

## **3. The decision table**

| Your requirement                        | Service     | Reason                               |
| --------------------------------------- | ----------- | ------------------------------------ |
| Store datasets, images, videos, backups | S3          | Object storage                       |
| Shared files across Linux instances     | EFS         | General-purpose NFS                  |
| Windows applications need shared files  | FSx Windows | SMB + NTFS                           |
| HPC / massive parallel processing       | FSx Lustre  | High-performance parallel filesystem |

## **4. Three important corrections to your mental model**

1. **EFS isn't the default for every kind of file sharing.** It is primarily a managed NFS filesystem for Linux workloads. Windows-native SMB workloads generally need FSx for Windows.
2. **FSx isn't simply an upgraded EFS.** It provides different specialised filesystem technologies. Choose based on protocols, compatibility and workload performance.
3. **HPC means High Performance Computing, not disaster recovery.** Think scientific simulations, large-scale ML training and parallel data processing.

There are also FSx for NetApp ONTAP and FSx for OpenZFS, which support other specialised filesystem requirements.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Decision Guides+1



## **5. The mental model I want you to remember**

**First decide how your application accesses data. Then decide what characteristics it requires.**

- Object API → S3.
- General-purpose shared Linux filesystem → EFS.
- Windows-native filesystem → FSx Windows.
- High-performance parallel filesystem → FSx Lustre.

One final distinction: if you only need a disk attached to one EC2 instance, consider **EBS**, not EFS or FSx. That's block storage, a different access model.

This is the decision-making process an engineer should use: **access pattern → operating-system/protocol compatibility → performance requirements → storage service.**

---------------