# IAM — Identity and Access Management

## I. 🧠 WHAT IS IT?

**IAM controls who can access AWS and what they are allowed to do.**

Think:

```text
WHO are you?        → Identity
WHAT can you do?    → Permissions
WHERE can you do it? → AWS resources
```

IAM is a **global AWS service**. It includes identities such as users, groups, and roles, plus policies that define permissions. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_identity-management.html?utm_source=chatgpt.com)

---

## II. 🎯 WHY?

Without IAM:

> Anyone with AWS access could potentially create/delete resources, access data, or generate huge costs.

IAM lets you enforce **least privilege**:

> Give a person/workload **only the permissions required for its job — nothing more.** [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started-reduce-permissions.html?utm_source=chatgpt.com)

### The basic chain

```text
Person
  ↓
IAM User / Role
  ↓
Policy
  ↓
Permissions
  ↓
AWS Resources
```

---

## III. 🏗️ WHERE DOES IT FIT?

IAM is **security/access control**, not part of the data-processing pipeline itself.

```text
                    ┌── IAM → Who can access what?
                    │
Source → Ingestion → Storage → Catalog
                         ↓
                   Transformation
                         ↓
                    Analytics → BI
```

IAM sits **across the entire architecture** and controls access to the services/resources.

---

## IV. 📍 WHEN DO I USE IT?

### Example 1 — Developer access

```text
Problem → Developers need EC2 access
Service → IAM
Why     → Give developers only required EC2 permissions
```

### Example 2 — Different teams

```text
Problem → Data engineers and analysts need different access
Service → IAM Groups + Policies
Why     → Assign permissions by job/function
```

### Example 3 — Application/workload access

```text
Problem → An AWS workload needs access to S3
Service → IAM Role
Why     → Give the workload temporary permissions
```

**Important modern AWS distinction:** IAM isn't just about users. **IAM roles are extremely important for workloads and AWS services.** AWS recommends roles rather than creating long-lived credentials for many workload scenarios. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_identity-management.html?utm_source=chatgpt.com)

---

## V. 🚫 ALTERNATIVES

### IAM User vs IAM Group vs IAM Role

| Concept | Mental model |
|---|---|
| **User** | A specific identity/person |
| **Group** | Collection of users with common permissions |
| **Role** | Temporary permissions that an identity/workload can assume |

Groups **only contain users** and cannot contain other groups. A user can belong to multiple groups. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html?utm_source=chatgpt.com)

### The key difference is:

```text
User  → "This specific identity"
Group → "These users share these permissions"
Role  → "Whoever assumes this role gets these permissions"
```

Also, for modern organizations, **IAM Identity Center** is commonly used for workforce access instead of creating IAM users for every human. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_identity-management.html?utm_source=chatgpt.com)

---

## VI. 🔗 IMPORTANT RELATIONSHIPS

```text
IAM User
   ↓
belongs to
   ↓
IAM Group
   ↓
has
   ↓
IAM Policy
   ↓
allows/denies
   ↓
AWS Actions on Resources
```

Example:

```text
DataEngineer
     ↓
DataEngineers group
     ↓
Policy
     ↓
s3:GetObject
     ↓
S3 bucket
```

Policies are generally JSON documents describing **actions, resources, and conditions**. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

### Critical rule

```text
New IAM user
     ↓
No permissions by default
     ↓
Attach permissions
```

AWS does **not** automatically give an IAM user access to AWS services. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_controlling.html?utm_source=chatgpt.com)

---

## VII. ⚠️ COMMON PROBLEMS

| Problem | Likely cause | First check |
|---|---|---|
| `AccessDenied` | Missing permission | IAM policy |
| User can access too much | Over-permissioned policy | Least privilege |
| User can't access service | No applicable `Allow` | User/group/role policies |
| Wrong team access | Incorrect group membership | IAM groups |
| Application credentials exposed | Long-lived credentials | Use IAM roles where appropriate |

### Root user

The **root user is the account-level identity created when the AWS account is created**.

Don't use it for normal daily work. AWS recommends tightly controlling it and using it only for tasks that specifically require root access. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_identity-management.html?utm_source=chatgpt.com)

---

## VIII. ⚖️ KEY TRADE-OFFS

1. **More permissions → easier initially, higher security risk**
2. **Least privilege → safer, but requires proper permission design**
3. **Groups → easier permission management than assigning policies individually**

AWS recommends least privilege, and AWS-managed policies may be broader than what your specific workload actually requires. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started-reduce-permissions.html?utm_source=chatgpt.com)

---

## IX. 🧑‍💻 ENGINEER MENTAL MODEL

Don't think:

> "IAM = creating users."

Think:

> **IAM = AWS access-control system.**

It answers:

```text
WHO?
  ↓
CAN DO WHAT?
  ↓
ON WHICH RESOURCE?
  ↓
UNDER WHICH CONDITIONS?
```

For a Data Engineer, you'll constantly encounter IAM when dealing with **S3, Glue, Athena, Redshift, Lambda, EMR, Kinesis, etc.**

---

## X. 📝 MEMORY CARD

**What:** AWS identity and access control service.

**Why:** Control who/what can access AWS resources.

**Use when:** A person, application, or AWS service needs permissions.

**Avoid:** Using root or overly broad permissions for everyday work.

**Remember:** **Identity → Policy → Permission → Resource**

### 🔥 One thing to remember from this lecture

```text
ROOT
  ↓
Don't use routinely
  ↓
IAM identities
  ↓
Users / Groups / Roles
  ↓
Policies
  ↓
Least privilege
  ↓
Access to AWS resources
```

[AWS IAM official documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html?utm_source=chatgpt.com)

----------------