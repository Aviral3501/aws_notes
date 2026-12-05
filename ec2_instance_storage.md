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
