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

# What is the core difference between an IAM Group and an IAM Role?


Yes — you're very close, but there is **one important correction**:

> **A group is a collection of users. A role is not a collection of permissions attached to a user. A role is an identity that can be assumed by a user, AWS service, or application.**

The easiest mental model is:

```text
USER
  ↓ can belong to
GROUP
  ↓ provides permissions

USER
  ↓ can assume
ROLE
  ↓ provides permissions
```

### The core difference

| | IAM Group | IAM Role |
|---|---|---|
| What is it? | Container for **users** | An **identity/permission set that can be assumed** |
| Main purpose | Organize users + give them common permissions | Give permissions to whoever/whatever assumes it |
| Can contain users? | ✅ Yes | ❌ No |
| Can a user belong to multiple? | ✅ Yes | A user can assume multiple roles |
| Can AWS services use it? | ❌ No | ✅ Yes |
| Typical example | `DataEngineers` group | `S3ReadOnlyRole` |
| Credentials | User's own credentials | Temporary credentials when role is assumed |

### Here's the important distinction

Suppose you have:

```text
Alice
Bob
Charles
```

You create:

```text
DataEngineers
├── Alice
├── Bob
└── Charles
```

And attach:

```text
DataEngineers
    ↓
S3ReadPolicy
```

Now Alice, Bob, and Charles all get those permissions **because they're members of the group**.

---

Now imagine Alice needs to temporarily perform an administrative task.

You create:

```text
AdminRole
    ↓
AdministratorPolicy
```

Alice can **assume** that role:

```text
Alice
   ↓
assume
   ↓
AdminRole
   ↓
Administrator permissions
```

After she stops assuming the role, she doesn't continue operating with those role permissions.

---

### And this is where roles become REALLY important

A role doesn't have to be used by a human.

For example:

```text
Glue Job
    ↓
assume IAM Role
    ↓
S3 permissions
    ↓
Read/write data
```

There isn't a "Glue user."

The Glue job gets an IAM **role** that gives it permission to access S3.

That's one of the biggest reasons roles exist.

---

### So your statement needs one correction

You said:

> "A role is something that each user can have."

Better:

> **A user can assume one or more roles, but a role isn't something permanently owned by the user.**

And:

> **A user can belong to multiple groups.**

So:

```text
                    USER
                  /      \
             belongs     assumes
               ↓           ↓
            GROUP        ROLE
               ↓           ↓
         common access   temporary/access context
```

### 🧠 The simplest memory trick

**Group = "Who are you grouped with?"**

**Role = "What permissions can you temporarily act as?"**

For a Data Engineer, remember this especially:

```text
Human
  → IAM Identity Center / user
  → assume role
  → access AWS resources

AWS service / application
  → assume role
  → access AWS resources
```

**That's the fundamental reason roles are different from groups.**

---------------

# ❓ What is IAM, and how do IAM users, groups, policies, and permissions work?

You're right — the previous version compressed the transcript **too aggressively**. For these AWS course notes, I'll preserve the **important conceptual details and constraints**, while removing only repetition and instructor filler.

## I. 🧠 WHAT IS IAM?

**IAM (Identity and Access Management)** is AWS's service for controlling **who can access AWS and what they are allowed to do**.

IAM is a **global service**.

The main concepts introduced here are:

```text
IAM
├── Root User
├── Users
├── Groups
├── Policies
└── Roles
```

> **Important:** This lecture mainly introduces **root user, users, groups, policies, and least privilege**. Roles are covered separately.

---

## II. 👤 ROOT USER

When an AWS account is created, AWS creates a **root user** for that account.

The root user has extremely broad access.

### Recommended mental model

```text
AWS Account
     ↓
Root User
     ↓
Set up / account-level tasks
     ↓
Don't use for normal daily work
```

You should **not use or share the root user's credentials for everyday AWS work**.

Instead:

```text
Root
  ↓
Create/manage appropriate identities
  ↓
Use those identities for normal work
```

---

## III. 👤 IAM USER

An **IAM user represents an individual identity** within an AWS account.

Example:

```text
Organization
│
├── Alice
├── Bob
├── Charles
├── David
├── Edward
└── Fred
```

Each of these can be represented by an IAM user.

### Important

A user does **not automatically get permissions simply because the user exists**.

Permissions must be provided through appropriate IAM policies.

---

## IV. 👥 IAM GROUP

An **IAM group is a collection of IAM users** that need common permissions.

Example:

```text
Developers
├── Alice
├── Bob
└── Charles

Operations
├── David
└── Edward
```

Instead of individually giving Alice, Bob, and Charles the same permissions:

```text
Alice   → policy
Bob     → policy
Charles → policy
```

you can attach the policy to:

```text
Developers Group
        ↓
     Policy
        ↓
Alice + Bob + Charles
```

### ⚠️ Important group rules

**1. Groups can contain users, but not other groups.**

```text
Group
├── User ✅
├── User ✅
└── Group ❌
```

IAM groups **cannot be nested**.

**2. A user does NOT have to belong to a group.**

```text
Fred
 ↓
No group
```

This is possible, although organizing users into groups is generally preferable when they share permissions.

**3. A user can belong to multiple groups.**

For example:

```text
Charles
   ├── Developers
   └── Audit
```

This allows Charles to receive permissions from both groups.

---

## V. 📜 IAM POLICY

A **policy defines permissions**.

IAM policies are generally written as **JSON documents**.

You don't need to think of this as programming.

Conceptually, a policy says:

> **Who/what is allowed to perform which actions on which AWS resources, possibly under certain conditions.**

For example, conceptually:

```text
Allow
  ↓
EC2 actions
  ↓
Describe resources
```

or:

```text
Allow
  ↓
S3 actions
  ↓
Read objects
```

Policies can be attached to identities such as users, groups, or roles.

---

## VI. 🔐 PERMISSIONS + LEAST PRIVILEGE

The purpose of users/groups/policies is ultimately:

```text
Identity
   ↓
Permissions
   ↓
AWS Resources
```

You **should not give everyone permission to do everything**.

Why?

### Security

A user with excessive permissions could access or modify resources they shouldn't.

### Cost

A user with broad permissions could accidentally create expensive AWS resources.

Therefore AWS follows the:

> **Principle of Least Privilege**

Meaning:

> Give an identity **only the permissions it actually needs** to perform its job.

Example:

```text
Data Analyst
     ↓
Needs Athena + S3 read
     ↓
Give Athena + required S3 permissions
     ↓
Don't automatically give EC2 admin access
```

---

## VII. 🔗 HOW THESE CONCEPTS CONNECT

This is the important mental map:

```text
                    AWS ACCOUNT
                         │
                    Root User
                         │
                  create/manage
                         ↓
                  IAM USERS
                  /    |     \
                 /     |      \
                ↓      ↓       ↓
             Group   Group    No Group
               │
               ↓
            Policy
               │
               ↓
          Permissions
               │
               ↓
          AWS Resources
```

And because users can belong to multiple groups:

```text
                  Alice
                 /     \
                ↓       ↓
          Developers   Audit
                ↓       ↓
             Policy   Policy
                \       /
                 ↓     ↓
              Permissions
```

---

## VIII. ⚠️ IMPORTANT DETAILS TO REMEMBER

| Concept | Key point |
|---|---|
| **IAM** | Global AWS service |
| **Root user** | Created with the AWS account; don't use routinely |
| **IAM User** | Represents an individual identity |
| **IAM Group** | Collection of users |
| **Group nesting** | ❌ Groups cannot contain groups |
| **User without group** | ✅ Allowed |
| **User in multiple groups** | ✅ Allowed |
| **IAM Policy** | Defines permissions |
| **Policy format** | JSON document |
| **Least privilege** | Give only required permissions |

---

## IX. 🧑‍💻 ENGINEER MENTAL MODEL

Don't think of IAM as simply **"creating users."**

Think:

```text
IAM
 ↓
IDENTITY
 ↓
Who is this?
 ↓
POLICY
 ↓
What are they allowed to do?
 ↓
RESOURCE
 ↓
What can they access?
```

And groups are primarily a **permission-management mechanism**:

```text
Users with similar responsibilities
            ↓
          Group
            ↓
      Common policies
            ↓
    Common permissions
```

---

## X. 📝 MEMORY CARD

**What:** IAM controls identities and access to AWS resources.

**Root:** Account-level identity; don't use for routine work.

**User:** Represents an individual identity.

**Group:** Collection of users; cannot contain groups.

**Policy:** JSON document defining permissions.

**Important:** A user can belong to **multiple groups** or **no group at all**.

**Remember:** **Users → Groups → Policies → Permissions → AWS Resources**

### One distinction to keep in your mind

```text
USER
→ WHO is accessing AWS?

GROUP
→ WHICH USERS should share permissions?

POLICY
→ WHAT are they allowed to do?

ROLE
→ WHO/WHAT can temporarily assume these permissions?
```

This is the level of detail I'll maintain for your AWS transcript notes: **not a transcript rewrite, but also not an aggressive summary that removes the small conceptual rules you're expected to recognize later.**

----------------

# ❓ If a user belongs to multiple IAM groups, how are conflicting permissions evaluated?

This is a **very important IAM concept**. The key thing to understand is:

> **IAM does NOT have a hierarchy where one group "wins" over another. AWS evaluates all applicable policies together.**

## 🧠 The core rule

Think of it like this:

```text
User
 │
 ├── Group A → Allow Read
 │
 ├── Group B → Allow Read + Write
 │
 └── Group C → No Allow
          ↓
     ALL policies evaluated
          ↓
      Effective access
```

If **any applicable policy gives an `Allow`**, the action can generally be performed — **unless an applicable `Explicit Deny` overrides it**.

### The fundamental rule:

```text
Explicit Deny
      ↓
   ALWAYS WINS
      ↓
Allow
      ↓
If no Allow → Implicit Deny
```

So there are effectively three situations.

---

## 1. ❌ No group allows the action

Suppose:

```text
Group A → No S3 access
Group B → S3 Read
Group C → No S3 access
```

You try:

```text
s3:PutObject
```

There is no applicable `Allow` for `PutObject`.

Result:

```text
❌ DENIED
```

This is an **implicit deny**.

---

## 2. ✅ One group allows it

Suppose:

```text
Group A → No S3 access
Group B → S3 Read
Group C → S3 Read + Write
```

You try:

```text
s3:GetObject
```

Both B and C allow it.

Result:

```text
✅ ALLOWED
```

It doesn't matter that Group A doesn't give you access.

**Lack of an Allow is not a Deny.**

That's an extremely important distinction.

---

## 3. 🚨 One policy explicitly denies it

Now suppose:

```text
Group A → Allow Read
Group B → Allow Read + Write
Group C → Explicit Deny Write
```

You try:

```text
s3:PutObject
```

You have:

```text
Group B → Allow Write
Group C → Deny Write
```

Result:

```text
❌ DENIED
```

Because:

> **Explicit Deny beats Allow.**

---

# 🔥 Your exact scenario

You said:

> "I'm in three groups. One gives me nothing, one gives me Read, and one gives me Read + Write. I only want to perform Read."

Suppose:

```text
                    YOU
                     │
        ┌────────────┼────────────┐
        ↓            ↓            ↓
     Group A      Group B      Group C
     No access      Read      Read + Write
```

You want:

```text
Read → ✅
Write → ❌
```

But if Group C genuinely gives you:

```text
Allow s3:PutObject
```

then **you have Write permission**.

AWS doesn't know:

> "I personally don't want to use Write."

Your effective permission is based on what your policies allow you to do.

So:

```text
Read
→ Allowed

Write
→ Allowed
```

---

# ⚠️ This is where your mental model needs to change

Don't think:

```text
Group A
  ↓
Group B
  ↓
Group C
  ↓
Which one has priority?
```

Think:

```text
                 USER
                   │
       ┌───────────┼───────────┐
       ↓           ↓           ↓
    Policy A    Policy B    Policy C
       │           │           │
       └───────────┼───────────┘
                   ↓
            Policy Evaluation
                   ↓
          ┌────────┴────────┐
          ↓                 ↓
   Explicit Deny?       Allow exists?
       YES                  YES
        ↓                    ↓
      DENY                 ALLOW
```

There is **no "Group C overrides Group B" concept**.

---

# 🧠 Then how do you solve your "I only want Read here" problem?

This is where **policy design** becomes important.

Suppose you're a Data Engineer and you need:

```text
S3 Bucket A → Read + Write
S3 Bucket B → Read only
```

You shouldn't simply give:

```text
User → S3 Read + Write everywhere
```

Instead, scope the permissions:

```text
S3 Bucket A
→ Read + Write

S3 Bucket B
→ Read only
```

For example:

```text
Bucket A
├── GetObject     ✅
└── PutObject     ✅

Bucket B
├── GetObject     ✅
└── PutObject     ❌
```

The **resource scope** matters.

---

# 🔐 What if I need completely different permission sets?

This is one reason **IAM Roles** become extremely useful.

Instead of giving one user every possible permission permanently:

```text
User
 ├── Read
 ├── Write
 ├── Admin
 └── Other permissions
```

you can have:

```text
User
 ├── Assume ReadOnlyRole
 │       ↓
 │    Read permissions
 │
 └── Assume DataEngineerRole
         ↓
      Read + Write
```

Now you're deliberately choosing the access context you need.

This is particularly important for **privileged access**.

---

# 🧩 One more important concept: Explicit Deny

You might wonder:

> "Can I just create another group called `NoWrite` and put the user in it?"

Yes, technically you can create an explicit Deny policy, but **don't think of groups as a priority system**.

For example:

```text
Group A
→ Allow S3 Write

Group B
→ Deny S3 Write
```

Result:

```text
Allow + Explicit Deny
         ↓
       DENY
```

But explicit denies should be used deliberately because they can make permission management harder to reason about.

---

# ⚠️ There are additional policy layers

For your current level, remember the basic model:

```text
ALLOW + ALLOW
     ↓
  ALLOWED

ALLOW + NO ALLOW
     ↓
  ALLOWED

NO ALLOW
     ↓
  DENIED

ALLOW + EXPLICIT DENY
     ↓
  DENIED
```

Later you'll encounter things such as:

- **Permission boundaries**
- **SCPs** in AWS Organizations
- **Resource-based policies**
- **Session policies**

These can affect the final effective permissions.

But don't mix those into your basic IAM mental model yet.

---

## 🧑‍💻 Engineer Mental Model

The most important sentence to remember is:

> **IAM doesn't choose the "strongest" or "highest-priority" group. It evaluates applicable permissions together. An explicit Deny overrides an Allow; otherwise, an applicable Allow grants the action.**

So for your mind map:

```text
IAM POLICY EVALUATION

Explicit Deny → ❌ always wins

No Allow → ❌ implicit deny

Allow exists + no Explicit Deny → ✅ allowed
```

And **this is why having an unnecessary `Write` permission is a real security problem**: if your policies give you Write, AWS doesn't care that you intended to only Read. Your effective permissions determine what you can do.

------------

# ❓ How do IAM policies work, and what are the components of an IAM policy?

This lecture is important because it moves from **"IAM gives permissions"** to **"how exactly are those permissions represented and attached?"**

---

## I. 🧠 WHAT IS AN IAM POLICY?

An **IAM policy is a JSON document that defines permissions** — essentially:

> **What actions are allowed/denied, on which resources, and under what conditions.**

Policies can be attached to **users, groups, and roles** as identity-based policies. [AWS Documentation](https://docs.aws.amazon.com/us_en/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

Think:

```text
IAM Identity
     ↓
Policy
     ↓
Permissions
     ↓
AWS Resource
```

---

## II. 👥 HOW POLICIES ARE ATTACHED

There are three important cases from the lecture.

### 1. Policy attached to a GROUP

```text
Developers Group
├── Alice
├── Bob
└── Charles

       ↓
   Policy A
       ↓
All three inherit Policy A
```

So if a policy is attached to the **Developers group**, Alice, Bob, and Charles receive the permissions defined by that policy.

---

### 2. Policy attached directly to a USER

This is called an **inline policy** when the policy is embedded directly into that user.

```text
Fred
 ↓
Inline Policy
 ↓
Fred's permissions
```

Fred doesn't have to belong to a group.

He can have:

```text
Fred
├── No Group
└── Inline Policy
```

Or:

```text
Fred
├── Developers Group
└── Inline Policy
```

Both are possible.

AWS defines inline policies as policies with a strict **one-to-one relationship** with the identity they're embedded in. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

---

### 3. User belongs to MULTIPLE groups

This is the important part from your previous question.

```text
Charles
   │
   ├── Developers
   │      ↓
   │   Policy A
   │
   └── Audit
          ↓
       Policy B
```

Charles receives permissions from **both applicable policies**.

Similarly:

```text
David
   │
   ├── Operations
   │      ↓
   │   Policy C
   │
   └── Audit
          ↓
       Policy B
```

So David receives permissions from both.

### Mental model

```text
User
 ↓
All groups they belong to
 ↓
All applicable policies
 ↓
Effective permissions
```

There isn't a single "group policy" that replaces another.

---

# III. 🏗️ IAM POLICY STRUCTURE

An IAM policy is a **JSON document**.

At a high level:

```text
Policy
│
├── Version
├── Id              (optional)
└── Statement
      │
      ├── Sid       (optional)
      ├── Effect
      ├── Principal* 
      ├── Action
      ├── Resource
      └── Condition (optional)

*depends on policy type
```

AWS's current documentation confirms these are the key policy elements. [AWS Documentation](https://docs.aws.amazon.com/us_en/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

---

# IV. 🔍 THE IMPORTANT POLICY ELEMENTS

These are the ones you **really need to recognize**.

## 1. `Version`

```json
"Version": "2012-10-17"
```

Specifies the **version of the IAM policy language** being used.

The current recommended policy language version is:

```text
2012-10-17
```

Don't interpret this as the year the policy was created.

It's the **policy language version**. [AWS Documentation](https://docs.aws.amazon.com/us_en/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

---

## 2. `Id`

```json
"Id": "MyPolicy"
```

An optional identifier for the **policy itself**.

Think:

```text
Id → identifies the policy
```

You don't need to focus heavily on this for now.

---

## 3. `Statement`

This is the **main body of the policy**.

A policy can contain **one or multiple statements**.

```text
Policy
  ↓
Statement 1
Statement 2
Statement 3
```

Each statement defines a particular permission rule.

AWS explicitly allows multiple statements within one policy. [AWS Documentation](https://docs.aws.amazon.com/us_en/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

---

## 4. `Sid`

`Sid` = **Statement ID**

It's an optional identifier for an individual statement.

Example:

```json
"Sid": "AllowS3Read"
```

Think:

```text
Policy
├── Statement 1 → Sid: AllowS3Read
└── Statement 2 → Sid: AllowS3Write
```

It's mainly useful for identifying/distinguishing statements. [AWS Documentation](https://docs.aws.amazon.com/eu_eu/IAM/latest/UserGuide/reference_policies_elements_sid.html?utm_source=chatgpt.com)


---

# V. ⭐ THE 4 MOST IMPORTANT ELEMENTS

The course specifically wants you to become comfortable with:

```text
Effect
Principal
Action
Resource
```

And you should also understand `Condition`.

---

## 1. `Effect` → ALLOW or DENY

```json
"Effect": "Allow"
```

or:

```json
"Effect": "Deny"
```

It answers:

> **Should this statement allow or deny the specified action?**

```text
Effect
├── Allow
└── Deny
```

---

## 2. `Principal` → WHO?

This answers:

> **Who is this policy statement applying to?**

For example:

```text
Alice
An IAM role
Another AWS account
An AWS service
```

### ⚠️ Important correction to the transcript

The instructor's explanation is simplified.

**`Principal` is used in resource-based policies and role trust policies.**

For an ordinary **identity-based policy attached directly to a user/group/role, you do NOT specify `Principal`** — the identity to which the policy is attached is implicitly the principal. [AWS Documentation](https://docs.aws.amazon.com/us_en/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

This distinction is worth remembering because you'll see it later.

```text
Identity-based policy
→ Principal is implicit

Resource-based policy
→ Principal is specified
```

---

## 3. `Action` → WHAT?

This answers:

> **Which AWS API actions are allowed or denied?**

Example:

```json
"Action": "s3:GetObject"
```

Means:

```text
S3
 ↓
GetObject
 ↓
Read an object
```

You can specify multiple actions.

Conceptually:

```text
Action
├── s3:GetObject
├── s3:PutObject
└── s3:DeleteObject
```

---

## 4. `Resource` → WHERE?

This answers:

> **Which AWS resource does the action apply to?**

For example:

```text
Action   → s3:GetObject
Resource → specific S3 bucket/object
```

So you can think:

```text
Action
  ↓
WHAT can I do?

Resource
  ↓
WHERE can I do it?
```

---

## 5. `Condition` → UNDER WHAT CIRCUMSTANCES?

This is optional.

It answers:

> **Under what conditions should this statement apply?**

For example, conceptually:

```text
Allow S3 access
ONLY IF
request comes from a particular condition
```

Conditions can restrict when a permission applies. [AWS Documentation](https://docs.aws.amazon.com/us_en/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

---

# VI. 🧩 PUTTING IT ALL TOGETHER

Here's the most useful mental model:

```text
                 POLICY
                    │
              ┌─────┴─────┐
              ↓           ↓
          STATEMENT 1   STATEMENT 2
              │
       ┌──────┼──────┬─────────┐
       ↓      ↓      ↓         ↓
    Effect  Action Resource Condition
      │
   Allow/Deny
```

For a resource-based policy, you also have:

```text
Principal
   ↓
WHO?
```

So the core question becomes:

```text
WHO
 ↓
CAN/CANNOT
 ↓
DO WHAT
 ↓
TO WHICH RESOURCE
 ↓
UNDER WHAT CONDITION?
```

That's essentially the IAM policy language.

---

# VII. 🧠 A SIMPLE EXAMPLE

Imagine:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-data/*"
    }
  ]
}
```

Don't worry about memorizing the JSON.

Read it like English:

```text
Effect
→ Allow

Action
→ s3:GetObject

Resource
→ company-data objects
```

Therefore:

> **Allow reading objects from the company-data S3 bucket.**

That's the level of understanding you want first.

---

# VIII. 🔗 IMPORTANT RELATIONSHIP: GROUP → POLICY → USER

Your previous question now connects directly to this lecture:

```text
Developers Group
       ↓
   Policy A
       ↓
 ┌─────┼─────┐
 ↓     ↓     ↓
Alice Bob  Charles
```

If Charles also belongs to Audit:

```text
                Charles
                /     \
               ↓       ↓
         Developers   Audit
              ↓         ↓
          Policy A    Policy B
               \       /
                ↓     ↓
            Effective
            permissions
```

So **Charles doesn't have "one policy."**

His effective permissions can come from multiple applicable policies.

---

# IX. ⚠️ COMMON CONFUSION

### `Policy` ≠ `Permission`

Think:

```text
Policy
→ JSON document describing rules

Permission
→ What those rules actually allow/deny
```

For example:

```text
Policy
 ↓
Effect = Allow
Action = s3:GetObject
Resource = Bucket A
 ↓
Permission
 ↓
Can read objects in Bucket A
```

---

### `Principal` ≠ `User`

A **principal** is the entity making a request / receiving access in contexts where the policy specifies one.

It can include IAM users, roles, AWS accounts, federated users, and AWS services depending on the policy context. A group itself is **not** a principal. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html?utm_source=chatgpt.com)

---

# X. 🧑‍💻 ENGINEER MENTAL MODEL

When you see an IAM policy, don't stare at the JSON.

Translate it into five questions:

```text
1. WHO?       → Principal
2. ALLOW/DENY? → Effect
3. WHAT?      → Action
4. WHERE?     → Resource
5. WHEN?      → Condition
```

Then remember:

```text
User
 ↓
Groups / Direct policies
 ↓
Applicable policies
 ↓
Policy evaluation
 ↓
Effective permissions
```

---

# XI. 📝 MEMORY CARD

**What:** IAM policy = JSON document defining access rules.

**Version:** Policy language version; normally `2012-10-17`.

**Statement:** Individual permission rule; one policy can contain multiple statements.

**Effect:** `Allow` or `Deny`.

**Principal:** Who receives/uses the permission in resource-based/trust policies; implicit for identity-based policies.

**Action:** What API operation is allowed/denied.

**Resource:** Which AWS resource the action applies to.

**Condition:** When/under what circumstances the rule applies.

**Remember:**  
> **WHO → CAN/CANNOT → DO WHAT → ON WHAT → UNDER WHAT CONDITION** [AWS Documentation](https://docs.aws.amazon.com/us_en/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com)

------------------

# ❓ What are the three ways to access AWS: Management Console, CLI, and SDK?

This lecture is mainly teaching **how you interact with AWS programmatically**, and how credentials fit into each method.

---

## I. 🧠 WHAT ARE THE THREE ACCESS METHODS?

AWS can be interacted with through three main interfaces:

```text
                    AWS
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
  Management       AWS CLI        AWS SDK
   Console
       ↓             ↓             ↓
    Browser        Terminal      Application
```

### 1. Management Console

The **web-based graphical interface**.

You open AWS in your browser and click through services/resources.

```text
Browser
   ↓
AWS Management Console
   ↓
AWS Services
```

Authentication is typically through your AWS identity's sign-in credentials, with MFA where configured.

---

### 2. AWS CLI

**CLI = Command Line Interface**

A command-line tool that lets you interact with AWS services from your terminal.

Example:

```bash
aws s3 ls
```

Instead of:

```text
Browser → S3 → Click around → View buckets
```

you can do:

```text
Terminal → aws s3 ls → AWS API → Result
```

AWS describes the CLI as an open-source tool for interacting with AWS services through commands in a command-line shell. [AWS Documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html?utm_source=chatgpt.com)

---

### 3. AWS SDK

**SDK = Software Development Kit**

A collection of **language-specific libraries** that lets your application communicate with AWS programmatically.

For example:

```text
Python Application
       ↓
    Boto3
       ↓
    AWS APIs
       ↓
      S3
```

Instead of manually typing CLI commands, your **application code** calls AWS.

Examples include SDKs for:

```text
Python     → Boto3
JavaScript
Java
Go
.NET
PHP
Ruby
C++
```

---

# II. 🎯 WHY THREE DIFFERENT METHODS?

They solve different interaction problems.

| Method | You use it from | Main purpose |
|---|---|---|
| **Console** | Browser | Human, visual interaction |
| **CLI** | Terminal | Human + scripting/automation |
| **SDK** | Application code | Programmatic application interaction |

### Easy mental model

```text
Console
→ I want to manually manage AWS.

CLI
→ I want to manage AWS from commands/scripts.

SDK
→ My application needs to communicate with AWS.
```

---

# III. 🏗️ WHERE DOES THIS FIT?

All three ultimately interact with AWS through its APIs.

```text
                     AWS
                      ↑
              AWS APIs / Services
                ↑       ↑       ↑
                │       │       │
           Console     CLI     SDK
                │       │       │
             Browser  Terminal  Application
```

This is an important mental model:

> **The Console, CLI, and SDK are different ways of interacting with AWS; they aren't three different versions of AWS itself.**

---

# IV. 🔐 HOW DOES AUTHENTICATION WORK?

This is where **IAM credentials** come in.

For programmatic access, AWS needs credentials to authenticate your requests.

The course introduces:

```text
Access Key ID
+
Secret Access Key
```

Together, these form an access-key pair.

AWS says access keys can be used to sign programmatic requests made through the CLI or SDK. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html?utm_source=chatgpt.com)

Think of them approximately as:

```text
Access Key ID
→ "Who/which credential is this?"

Secret Access Key
→ "Prove you possess the secret."
```

### Important security rule

```text
Access Key ID
→ Treat as sensitive credential information

Secret Access Key
→ Treat like a password
```

**Never share your secret access key or commit it to Git/code.** AWS explicitly warns that anyone who obtains your access keys can potentially make AWS requests with the permissions available to those credentials. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/securing_access-keys.html?utm_source=chatgpt.com)

---

# V. 🔑 ACCESS KEYS → CLI + SDK

The lecture is teaching this simplified flow:

```text
IAM User
    ↓
Access Keys
    ↓
┌───────────────┐
│               │
↓               ↓
AWS CLI        AWS SDK
↓               ↓
Terminal       Application
│               │
└───────┬───────┘
        ↓
     AWS APIs
        ↓
    AWS Services
```

The **same type of access-key credentials** can be used by both the CLI and SDK.

For example:

```text
Access Key ID
Secret Access Key
       ↓
   AWS CLI
       ↓
      S3
```

or:

```text
Access Key ID
Secret Access Key
       ↓
   Boto3/Python
       ↓
      S3
```

---

# VI. ⚠️ IMPORTANT MODERN AWS CORRECTION

The course's explanation is useful for learning, but its statement that you should simply create IAM-user access keys for CLI/SDK access is **outdated as a general best practice**.

AWS now recommends **short-term credentials** where possible rather than long-lived IAM-user access keys. IAM Identity Center and IAM roles are important alternatives. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html?utm_source=chatgpt.com)

So don't build this mental model:

```text
CLI = IAM user access keys
SDK = IAM user access keys
```

Instead:

```text
CLI ─┐
     ├── Can authenticate using different credential mechanisms
SDK ─┘
```

Including:

```text
Short-term credentials
IAM Identity Center
IAM roles
IAM user access keys (mainly useful for sandbox/learning scenarios)
```

AWS specifically recommends short-lived credentials and says long-term IAM-user credentials should generally be avoided outside appropriate scenarios such as sandbox learning. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/intro-managing-iam.html?utm_source=chatgpt.com)

---

# VII. 🖥️ WHAT EXACTLY IS THE CLI?

The CLI is **not AWS itself**.

It's a tool installed on your computer.

```text
Your Computer
     ↓
AWS CLI
     ↓
AWS API
     ↓
AWS Service
```

For example:

```bash
aws s3 ls
```

means roughly:

```text
"CLI, call the AWS S3 API and list my buckets."
```

The CLI can also be used for **automation**.

Example:

```text
Script
  ↓
AWS CLI
  ↓
Create / modify / delete resources
```

That's why engineers use it heavily.

---

# VIII. 🧑‍💻 WHAT EXACTLY IS THE SDK?

The SDK is different because it lives **inside your application**.

Example:

```text
Python Application
       ↓
     Boto3
       ↓
   AWS API
       ↓
      S3
```

Suppose you're building a data pipeline:

```text
Python ETL
    ↓
Boto3
    ↓
Read files from S3
    ↓
Transform data
    ↓
Write results to S3
```

The application itself is interacting with AWS.

### CLI vs SDK

This distinction is worth remembering:

```text
CLI
→ I am using AWS from my terminal.

SDK
→ My software is using AWS from inside its code.
```

---

# IX. 🔗 IMPORTANT RELATIONSHIPS

### Console

```text
Human
 ↓
Browser
 ↓
Management Console
 ↓
AWS
```

### CLI

```text
Human / Script
 ↓
AWS CLI
 ↓
AWS API
 ↓
AWS
```

### SDK

```text
Application
 ↓
AWS SDK
 ↓
AWS API
 ↓
AWS
```

And authentication sits underneath:

```text
                 AWS
                  ↑
              AWS APIs
             ↑    ↑    ↑
            /     │     \
      Console    CLI     SDK
                    \
                 Credentials
```

---

# X. ⚠️ COMMON PROBLEMS

| Problem | Likely cause | First check |
|---|---|---|
| `AccessDenied` | Identity lacks permission | IAM policies |
| CLI can't authenticate | Credential/config issue | AWS credential/profile configuration |
| SDK can't access S3 | Wrong credentials/permissions | Credential source + IAM permissions |
| Credentials exposed | Secret committed/shared | Revoke/rotate credentials immediately |
| CLI works but SDK doesn't | Different credential/profile/configuration | Compare credential sources |

### Very important

If you accidentally expose a secret access key:

> **Don't just delete the leaked file and assume you're safe.**

The credential should be **revoked/deactivated/rotated** and the exposure investigated. AWS recommends rotating access keys if you believe they've been accidentally shared. [AWS Documentation](https://docs.aws.amazon.com/sdkref/latest/guide/access-users.html?utm_source=chatgpt.com)

---

# XI. 🧑‍💻 ENGINEER MENTAL MODEL

Think of AWS like a system with **multiple interfaces**:

```text
                    AWS
                     │
             ┌───────┼───────┐
             ↓       ↓       ↓
          Console   CLI     SDK
             │       │       │
           Human   Human   Application
                   /Script
```

The **CLI and SDK are especially important for Data Engineering** because you will eventually automate things instead of manually clicking through the console.

For example:

```text
Python / Airflow / Glue
        ↓
      SDK
        ↓
       S3
```

or:

```text
Deployment Script
        ↓
       CLI
        ↓
   AWS resources
```

---

# XII. 📝 MEMORY CARD

**Console:** Browser-based graphical interface for AWS.

**CLI:** Command-line tool for interacting with AWS services.

**SDK:** Language-specific libraries for using AWS from application code.

**Access Key:** Programmatic credential consisting of an access key ID + secret access key; long-term IAM-user keys are now generally discouraged.

**CLI vs SDK:** **CLI = terminal; SDK = application code.**

**Remember:**

```text
Console → Browser
CLI     → Terminal / Scripts
SDK     → Application Code
```

### 🔥 One-line mental model

> **Console = I operate AWS manually; CLI = I operate AWS from commands; SDK = my application operates AWS through code.**

-----------------

# ❓ How do AWS password policies and MFA protect IAM users?

This lecture introduces **two layers of protection for IAM identities**:

```text
IAM User
   ↓
Password Policy
   +
MFA
   ↓
Stronger authentication
```

The important idea is that **password policy strengthens the password**, while **MFA adds a second authentication factor**.

---

## I. 🧠 PASSWORD POLICY

A **password policy** defines the requirements for passwords used by IAM users in an AWS account.

You can configure things such as:

- Minimum password length
- Require uppercase letters
- Require lowercase letters
- Require numbers
- Require non-alphanumeric characters
- Allow users to change their own passwords
- Password expiration / rotation
- Prevent password reuse

AWS currently supports a custom minimum length of **6–128 characters** and password expiration of **1–1,095 days**. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html?utm_source=chatgpt.com)

### Mental model

```text
Password Policy
      ↓
Stronger password requirements
      ↓
Harder to guess / compromise
```

### Important detail

The password policy applies to **IAM user passwords**, not:

- The AWS account root user's password
- IAM access keys [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html?utm_source=chatgpt.com)


---

## II. 🎯 WHY?

A weak password is easier to compromise through password guessing or brute-force-style attacks.

So:

```text
Weak password
→ Higher risk

Strong password
→ Lower risk
```

But a strong password **alone isn't enough**.

That's where MFA comes in.

---

# III. 🔐 MFA — MULTI-FACTOR AUTHENTICATION

**MFA adds another authentication factor in addition to the password.**

The basic idea from the course is:

```text
Something you KNOW
        +
Something you HAVE
        ↓
       MFA
```

For example:

```text
Password
   +
Authenticator / Security Key
   ↓
Successful authentication
```

So if an attacker steals Alice's password:

```text
Attacker has:
Password ✅

Attacker doesn't have:
MFA device ❌

Result:
Authentication is much harder
```

AWS recommends MFA for the **root user and IAM users**, and currently recommends **phishing-resistant MFA such as passkeys and security keys** where possible. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

---

# IV. 🧩 MFA OPTIONS

The course mentions several MFA types. The current AWS terminology has evolved, so here's the updated mental model.

### 1. 📱 Virtual MFA / Authenticator App

A phone or other device runs an authenticator application that generates a **time-based one-time password (TOTP)**.

Examples include authenticator apps such as Google Authenticator.

```text
Phone
 ↓
Authenticator App
 ↓
6-digit code
 ↓
AWS login
```

Multiple tokens can be supported on one authenticator device. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

**Good for:** Easy, low-cost MFA when a phishing-resistant option isn't available.

---

### 2. 🔑 Passkey / Security Key

This is now the **preferred stronger option** from AWS.

Examples:

```text
YubiKey
Security key
Device-bound passkey
Synced passkey
```

These use **FIDO/WebAuthn public-key cryptography** and are designed to resist phishing. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

```text
Password
   +
FIDO security key / passkey
   ↓
AWS
```

### Important update to the course

The lecture calls this a **U2F Security Key**.

AWS has **deprecated U2F for new implementations**; current implementations use **WebAuthn/FIDO2**. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_fido.html?utm_source=chatgpt.com)

So for your notes:

> **Old course terminology: U2F → Current AWS terminology: FIDO2/WebAuthn security key or passkey.**

---

### 3. 🔢 Hardware TOTP Token

A physical device generates one-time authentication codes.

```text
Hardware token
      ↓
One-time code
      ↓
AWS
```

AWS still supports hardware TOTP tokens. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

---

### 4. 🇺🇸 GovCloud-specific example

The instructor mentions a special MFA device for AWS GovCloud and third-party providers.

**Don't spend much time memorizing the vendor names.**

The important exam/engineering concept is:

```text
MFA types
├── Passkeys / Security keys
├── Virtual authenticator
└── Hardware TOTP
```

---

# V. 🔗 PASSWORD + MFA TOGETHER

This is the actual security model:

```text
                 IAM USER
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
   Password Policy            MFA
          ↓                   ↓
   Stronger password     Second factor
          └─────────┬─────────┘
                    ↓
              Authentication
                    ↓
                AWS Access
```

### Think of it as:

```text
Password
→ "Something I know"

MFA
→ "Something I have / something I am"
```

Together, they provide much stronger protection than a password alone.

---

# VI. ⚠️ IMPORTANT CURRENT AWS DETAILS

### MFA is strongly recommended

AWS recommends MFA for:

```text
Root user
IAM users
```

And AWS currently recommends **phishing-resistant passkeys/security keys** where possible. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

### SMS MFA

The course doesn't discuss this, but it's useful to know because AWS's current documentation has changed:

> **AWS ended support for enabling SMS MFA.**

Use passkeys/security keys, virtual MFA, or hardware MFA instead. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

---

# VII. ⚠️ COMMON PROBLEMS

| Problem | Likely cause | First check |
|---|---|---|
| User can't sign in | Wrong password / expired password | Password policy + credentials |
| MFA code rejected | Wrong/unsynchronized authenticator | MFA device/time |
| Lost MFA device | No backup MFA configured | Registered MFA devices |
| Password expired | Password expiration policy | Account password policy |
| Account compromised despite strong password | MFA missing | MFA configuration |

AWS currently recommends registering **multiple MFA devices** where practical, so losing one doesn't necessarily lock you out. Up to **eight MFA devices** can be registered for an AWS account root user or IAM user. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

---

# VIII. ⚖️ KEY TRADE-OFFS

### Password policy

**Stronger requirements → better resistance to password attacks**

But:

**Too much complexity/rotation → worse usability and potentially poor password behavior.**

### MFA

**MFA → dramatically stronger authentication**

But:

**Lost/inaccessible MFA device → recovery problem**

That's why backup MFA devices are useful.

### Virtual MFA vs Security Key

```text
Virtual MFA
→ Cheap + convenient
→ TOTP
→ More vulnerable to phishing

Security key / Passkey
→ Stronger phishing resistance
→ Better security
→ Requires compatible device/setup
```

AWS currently recommends the second option where possible. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

---

# IX. 🧑‍💻 ENGINEER MENTAL MODEL

Don't think:

> **"Password policy = security."**

Think:

```text
Authentication Security

Password
   ↓
Strengthen the first factor

MFA
   ↓
Add another factor

Passkey / Security Key
   ↓
Strong phishing-resistant authentication
```

And remember:

> **Password policy protects the password. MFA protects the account even when the password is compromised.**

---

# X. 📝 MEMORY CARD

**Password Policy:** Rules controlling IAM user password strength, expiration, and reuse.

**MFA:** Adds an additional authentication factor beyond the password.

**Virtual MFA:** Authenticator app generating TOTP codes.

**Security Key / Passkey:** FIDO-based, phishing-resistant MFA; AWS's preferred option where possible.

**Hardware MFA:** Physical TOTP device.

**Remember:**  
**Password = something you know → MFA = additional factor → stronger authentication.**

### 🔥 One-line mental model

```text
Password Policy → Make the password harder to compromise
MFA             → Make a stolen password insufficient
Security Key    → Strongest/common phishing-resistant option
```

[AWS IAM MFA documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html?utm_source=chatgpt.com)

------------------

# ❓ How do I access AWS using the Management Console, CLI, and SDK?

## I. 🧠 WHAT IS IT?

AWS can be accessed through **three main interfaces**:

| Interface | What it is | Typical use |
|---|---|---|
| **Management Console** | Web-based GUI | Manually manage AWS |
| **AWS CLI** | Command-line tool | Commands, scripts, automation |
| **AWS SDK** | Programming libraries | AWS operations from application code |

All three ultimately interact with **AWS APIs**.

```text
                    AWS APIs
                       ↑
        ┌──────────────┼──────────────┐
        │              │              │
    Console          CLI            SDK
    Browser         Terminal       Application
```

---

## II. 🎯 WHY?

The important distinction is **how you interact with AWS**:

- **Console** → "I want to operate AWS manually."
- **CLI** → "I want to operate AWS from commands/scripts."
- **SDK** → "My application needs to operate AWS programmatically."

The CLI and SDK are especially important for Data Engineering because automation is a core part of real AWS work.

---

## III. 🏗️ WHERE DOES IT FIT?

```text
Your interaction
      ↓
Console / CLI / SDK
      ↓
AWS API
      ↓
AWS Service
      ↓
S3 / Glue / IAM / EC2 / etc.
```

### CLI

```text
Terminal
   ↓
AWS CLI
   ↓
AWS API
   ↓
AWS Service
```

Example:

```bash
aws s3 cp file.csv s3://my-bucket/
```

You are telling the AWS CLI to call the appropriate S3 API.

### SDK

```text
Your Python application
        ↓
      Boto3
        ↓
     AWS API
        ↓
       S3
```

So:

**CLI = you write commands**

**SDK = your application writes/calls AWS operations**

---

## IV. 📍 WHEN DO I USE IT?

### 1. Manually create/configure something
**Problem → Console → Why:**  
Need to inspect or configure an AWS resource interactively.

### 2. Automate repetitive operations
**Problem → CLI → Why:**  
Need to run AWS operations repeatedly through scripts or automation.

### 3. Build a data application/pipeline
**Problem → SDK → Why:**  
Your Python/Java/etc. application needs to interact with S3, Glue, DynamoDB, etc.

---

## V. 🚫 ALTERNATIVES

### Console vs CLI

**The key difference is:**

> **Console = manual interaction; CLI = command/script-based interaction.**

CLI is much more useful when you need **repeatability and automation**.

### CLI vs SDK

**The key difference is:**

> **CLI is a tool you operate; SDK is a library your application uses.**

---

## VI. 🔗 IMPORTANT RELATIONSHIPS

```text
Console
   ↓
AWS APIs

CLI
   ↓
AWS APIs

SDK
   ↓
AWS APIs
```

All roads lead to the **AWS API**.

The AWS CLI is implemented using AWS SDK components. For Python specifically, the AWS SDK is **Boto3**. [AWS Documentation](https://docs.aws.amazon.com/boto3/latest/guide/quickstart.html?utm_source=chatgpt.com)

---

## VII. ⚠️ IMPORTANT SECURITY DETAIL

The course says:

> CLI/SDK → access keys

That's **technically possible**, but this is an important current AWS correction.

### Access keys

An access key pair contains:

```text
Access Key ID      → identifies the credential
Secret Access Key  → secret credential
```

Both are used together for programmatic authentication. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html?utm_source=chatgpt.com)

**Never:**

- Share them with colleagues
- Commit them to Git
- Put them directly in application code
- Upload them to GitHub

AWS currently recommends **short-lived credentials** rather than long-lived IAM-user access keys whenever possible. [AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html?utm_source=chatgpt.com)

For modern local development, AWS recommends options such as **IAM Identity Center / temporary credentials** or console-based login rather than permanently storing IAM-user access keys. [AWS Documentation](https://docs.aws.amazon.com/sdkref/latest/guide/access-login.html?utm_source=chatgpt.com)

For this course, you may still encounter access keys because they're a simple way to learn CLI/SDK authentication.

---

## VIII. ⚖️ KEY TRADE-OFFS

| Method | Strength | Weakness |
|---|---|---|
| Console | Easy, visual | Poor for automation |
| CLI | Fast + scriptable | Requires command knowledge |
| SDK | Full application integration | Requires programming |

---

## IX. 🧑‍💻 ENGINEER MENTAL MODEL

Think:

```text
Console → Human → AWS
CLI     → Script → AWS
SDK     → Application → AWS
```

You don't learn three different AWS systems. **They are different interfaces for interacting with AWS APIs.**

For Data Engineering, you'll increasingly move from:

**Console → CLI → SDK + automation**

---

## X. 📝 MEMORY CARD

**What:** Console, CLI, and SDK are different ways to interact with AWS.

**Why:** Manual management → automation → application integration.

**CLI:** Commands/scripts → AWS APIs.

**SDK:** Application code → AWS APIs.

**Remember:** **Console = GUI | CLI = commands | SDK = code**

**Security:** Prefer **short-lived credentials** over long-lived access keys whenever possible. [AWS Documentation](https://docs.aws.amazon.com/en_en/cli/latest/userguide/getting-started-prereqs.html?utm_source=chatgpt.com)

-------------------


# ❓ What is AWS CloudShell and how is it different from my local terminal?

## I. 🧠 WHAT IS IT?

**AWS CloudShell is a browser-based terminal provided by AWS, directly inside the AWS Management Console.**

Instead of installing the AWS CLI and configuring credentials on your laptop, you get a **pre-configured shell environment** where AWS CLI is already installed and your console credentials are automatically made available. [AWS Documentation](https://docs.aws.amazon.com/cloudshell/latest/userguide/working-with-aws-cli.html?utm_source=chatgpt.com)

```text
Your Browser
     ↓
AWS Management Console
     ↓
AWS CloudShell
     ↓
AWS CLI
     ↓
AWS APIs
     ↓
AWS Services
```

Think of it as:

> **"A temporary Linux/PowerShell terminal hosted by AWS, accessible from my browser."**

---

## II. 🎯 WHY?

CloudShell solves a very practical problem:

> **"I want to use the AWS CLI, but I don't want to install/configure everything on my laptop."**

With CloudShell:

- AWS CLI is already installed.
- You don't need to manually configure credentials before using AWS services.
- You're already authenticated through your AWS Console session.
- You can immediately run commands such as `aws s3 ls`.
- You can upload/download files through the CloudShell interface. [AWS Documentation](https://docs.aws.amazon.com/cloudshell/latest/userguide/working-with-aws-cli.html?utm_source=chatgpt.com)

So for learning AWS, it's extremely convenient.

---

## III. 🏗️ WHERE DOES IT FIT?

CloudShell is **not another way of accessing AWS APIs**.

It's essentially an **AWS-hosted environment for using the CLI**.

```text
                  AWS
                   │
        ┌──────────┴──────────┐
        │                     │
   Management Console      CloudShell
        │                     │
      Browser              Terminal
                              │
                          AWS CLI
                              │
                         AWS APIs
```

Compare:

```text
LOCAL TERMINAL

Your Laptop
    ↓
AWS CLI
    ↓
Credentials
    ↓
AWS APIs
```

vs.

```text
CLOUDSHELL

AWS Browser Console
    ↓
CloudShell
    ↓
AWS CLI
    ↓
Console credentials
    ↓
AWS APIs
```

**The AWS CLI itself is basically the same idea. The difference is where the terminal runs and how authentication is provided.**

---

## IV. 📍 WHEN DO I USE IT?

### 1. Learning AWS CLI

**Problem → Need to practice AWS commands**

→ **CloudShell**

→ No local CLI installation/configuration required.

### 2. Quick AWS administration

**Problem → Need to run a few commands from another computer**

→ **CloudShell**

→ Open AWS Console → launch CloudShell → run commands.

### 3. Upload/download small files

**Problem → Need to move a script/config/test file into the shell**

→ **CloudShell**

→ Built-in upload/download functionality.

---

## V. 🚫 CLOUDSHELL vs LOCAL TERMINAL

**The key difference is where the environment lives.**

| | Local Terminal | CloudShell |
|---|---|---|
| Runs on | Your laptop | AWS |
| AWS CLI | Install yourself | Pre-installed |
| Credentials | Configure locally | Console credentials available |
| Internet | Your network | AWS environment |
| Files | Your computer | CloudShell environment |
| Convenience | More setup | Very convenient |
| Best for | Real development | AWS learning/admin/quick commands |

### Important:

CloudShell **doesn't replace your local terminal**.

If you're building serious scripts/applications locally, your laptop environment is usually more appropriate.

---

## VI. 🔗 IMPORTANT RELATIONSHIPS

### CloudShell + IAM

This is important from the previous IAM lecture.

When you launch CloudShell, the credentials associated with your AWS Console sign-in are made available to the CloudShell environment. [AWS Documentation](https://docs.aws.amazon.com/cloudshell/latest/userguide/sec-auth-with-identities.html?utm_source=chatgpt.com)

But:

> **CloudShell does NOT give you unlimited AWS permissions.**

Your IAM identity still determines what you can actually do.

```text
Console Login
     ↓
IAM Identity
     ↓
CloudShell
     ↓
AWS CLI
     ↓
IAM permissions determine
what the command can do
```

So if your IAM identity doesn't have permission to create an S3 bucket:

```bash
aws s3 mb s3://my-bucket
```

will still fail with an authorization error.

---

## VII. ⚠️ IMPORTANT CLOUDSHELL DETAILS

### 1. CloudShell is region-dependent

CloudShell isn't available in every AWS Region.

You select a Region for the CloudShell environment. If CloudShell isn't available in the selected console Region, AWS may use a nearby supported Region. [AWS Documentation](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com)

**Remember:**

```text
CloudShell Region ≠ necessarily every Region
your AWS resources are in
```

You can still operate on resources in other Regions by specifying the appropriate Region.

---

### 2. Your files can persist

This is a useful detail from the lecture.

CloudShell provides **up to 1 GB of persistent storage per Region**, located in your `$HOME` directory. [AWS Documentation](https://docs.aws.amazon.com/cloudshell/latest/userguide/working-with-aws-cloudshell.html?utm_source=chatgpt.com)

```text
$HOME
  ├── script.py       ← persists
  ├── demo.txt        ← persists
  └── project/
```

But files outside `$HOME` are temporary and can be recycled when the session ends. [AWS Documentation](https://docs.aws.amazon.com/cloudshell/latest/userguide/working-with-aws-cloudshell.html?utm_source=chatgpt.com)

Also, persistent storage is **per Region**:

```text
Mumbai CloudShell
    → its own $HOME storage

Singapore CloudShell
    → different $HOME storage
```

So don't think of CloudShell storage as one global filesystem.

---

### 3. Don't treat CloudShell as long-term storage

CloudShell is an environment for working, **not your data-storage solution**.

For long-term storage, use something like:

```text
S3 → long-term object storage
```

AWS currently retains unused CloudShell persistent storage for **120 days after the last session in that Region**, after which it can be deleted. [AWS Documentation](https://docs.aws.amazon.com/cloudshell/latest/userguide/limits.html?utm_source=chatgpt.com)

---

### 4. CloudShell is free to use, but AWS resources aren't automatically free

The CloudShell service provides persistent storage at no additional cost, but commands you execute can create/use other AWS resources that **may cost money**. [AWS Documentation](https://docs.aws.amazon.com/cloudshell/latest/userguide/limits.html?utm_source=chatgpt.com)

For example:

```text
CloudShell → free
     ↓
aws ec2 run-instances
     ↓
EC2 instance → potentially costs money
```

---

## VIII. ⚖️ KEY TRADE-OFFS

**1. Convenience vs control**

CloudShell is extremely convenient, but you have less control over the underlying environment than your own laptop.

**2. Temporary environment vs development machine**

Great for AWS commands and small scripts; not a replacement for your complete local development environment.

**3. Regional storage**

Your persistent CloudShell files are tied to the Region.

---

## IX. 🧑‍💻 ENGINEER MENTAL MODEL

Think of CloudShell as:

> **"AWS gives me a terminal inside the Console, already equipped with AWS CLI and already authenticated."**

The important part is that **CloudShell doesn't change how AWS works**.

You're still doing:

```text
CloudShell
    ↓
AWS CLI
    ↓
AWS API
    ↓
IAM authorization
    ↓
AWS service
```

For your AWS course, **CloudShell is probably the easiest way to practice CLI commands without worrying about local CLI installation and credential configuration.**

---

## X. 📝 MEMORY CARD

**What:** AWS-hosted browser terminal.

**Why:** Use AWS CLI without installing/configuring it locally.

**Authentication:** Your AWS Console credentials are made available to CloudShell.

**Storage:** Up to **1 GB persistent storage per Region** in `$HOME`.

**Region:** CloudShell availability and persistent storage are Region-specific.

**Remember:** **CloudShell = AWS-hosted terminal + pre-installed CLI + console authentication.**

---------------------

# IAM Roles

## I. 🧠 WHAT IS IT?

**IAM Role = a set of permissions that an AWS service or workload can temporarily assume.**

Unlike an IAM User, a role is **not meant for a human identity**. It is commonly attached to services such as EC2, Lambda, or CloudFormation so they can make AWS API calls on your behalf.

---

## II. 🎯 WHY?

AWS services sometimes need to access other AWS resources.

Instead of putting an access key/secret key inside the service:

```text
EC2 → IAM Role → Permissions → S3
```

The service gets temporary credentials through the role and uses them to perform allowed actions.

**Key idea:**  
> Give the workload a role, not your personal credentials.

---

## III. 🏗️ WHERE DOES IT FIT?

```text
Human
  ↓
IAM User / Identity
  ↓
AWS API

AWS Service / Workload
  ↓
IAM Role
  ↓
Permissions
  ↓
AWS Resources
```

Examples:

```text
EC2       → IAM Role → S3
Lambda    → IAM Role → DynamoDB
CloudFormation → IAM Role → AWS resources
```

---

## IV. 📍 WHEN DO I USE IT?

**EC2 needs to read from S3**  
→ EC2 IAM Role → allow S3 read → EC2 can access S3.

**Lambda needs to write to DynamoDB**  
→ Lambda IAM Role → allow DynamoDB write → Lambda can perform the operation.

**CloudFormation needs to create AWS resources**  
→ CloudFormation execution role → permissions to create/manage those resources.

---

## V. 🚫 ALTERNATIVES

**IAM User access keys**

Possible, but generally **not the right pattern for AWS workloads**.

The key difference is:

> **User = identity for a person/application identity.**  
> **Role = permissions that can be assumed by trusted entities, commonly AWS services/workloads.**

---

## VI. 🔗 IMPORTANT RELATIONSHIPS

```text
EC2
 ↓
IAM Role
 ↓
IAM Policies
 ↓
AWS permissions
 ↓
S3 / DynamoDB / etc.
```

Important distinction:

```text
Role      → identity/permission container that can be assumed
Policy    → defines what actions are allowed/denied
```

---

## VII. ⚠️ COMMON PROBLEMS

| Problem | Likely cause | First check |
|---|---|---|
| Access denied | Role lacks permission | Attached policies |
| EC2 cannot access S3 | Wrong/missing role | EC2 IAM role |
| Lambda API call fails | Insufficient role permissions | Lambda execution role |
| Role cannot be assumed | Trust configuration | Trust policy |

---

## VIII. ⚖️ KEY TRADE-OFFS

1. **More secure** → avoids embedding long-term AWS access keys in workloads.
2. **Least privilege matters** → giving the role excessive permissions creates security risk.
3. **Role ≠ policy** → the role is what the workload assumes; policies determine what it can do.

---

## IX. 🧑‍💻 ENGINEER MENTAL MODEL

Think of an IAM Role as a **temporary permission identity for a workload**.

```text
EC2/Lambda
    ↓
"Who am I allowed to act as?"
    ↓
IAM Role
    ↓
"What am I allowed to do?"
    ↓
IAM Policy
```

As a Data Engineer, you'll constantly see patterns like:

```text
Glue → IAM Role → S3
Lambda → IAM Role → DynamoDB
EC2 → IAM Role → S3
```

---

## X. 📝 MEMORY CARD

**What:** Permission identity that a workload/service can assume.  
**Why:** Lets AWS services access resources without hard-coded credentials.  
**Use when:** An AWS workload needs to call another AWS service.  
**Avoid when:** Don't use long-lived IAM user keys when a role-based approach is available.  
**Remember:** **Role = who the workload acts as; Policy = what it can do.**

----------------

# What is the difference between Role, Permission, and Policy?

Think of it simply:

```text
ROLE       = Who are you?
POLICY     = What rules apply?
PERMISSION = What specific action are you allowed to do?
```

### Example: EC2 wants to read from S3

```text
EC2
 ↓
IAM Role
 ↓
Policy
 ↓
Permission
 ↓
S3
```

- **Role:** `EC2-S3-Read-Role` → identity EC2 uses
- **Policy:** `S3ReadPolicy` → rules attached to the role
- **Permission:** `s3:GetObject` → specific action allowed

### 🧠 Easy memory

**Role = WHO → Policy = RULES → Permission = WHAT**

---------------

# What are IAM Credentials Report and IAM Access Advisor?

## I. 🧠 WHAT ARE THEY?

Two IAM security tools:

- **Credentials Report** → account-level report about **all IAM users and their credentials**
- **Access Advisor** → user-level view showing **which AWS services a user has accessed and when**

---

## II. 🎯 WHY?

### Credentials Report
Helps you audit the security status of IAM users.

Example:

```text
User: John
Password enabled: Yes
Access key: Active
MFA: No
```

### Access Advisor
Helps identify **unused permissions** and apply **least privilege**.

Example:

```text
User has permission to:
S3
EC2
DynamoDB
Lambda

Actually used:
S3
EC2

→ Review/remove unnecessary DynamoDB + Lambda access
```

---

## III. 📍 KEY DIFFERENCE

| Tool | Scope | Main purpose |
|---|---|---|
| **Credentials Report** | Account | Check IAM users' credential/security status |
| **Access Advisor** | User | See service access/usage and identify unused permissions |

### 🧠 Memory Card

**Credentials Report = "Are my users' credentials secure?"**

**Access Advisor = "What permissions are they actually using?"**

-----------

# What are the important IAM best practices?

## 🧠 The 8 things to remember

1. **Don't use the Root account** for normal work.  
   → Use it only for tasks that specifically require root.

2. **One IAM User = One physical person**  
   → Never share your user credentials.

3. **Use Groups**  
   → Assign permissions to groups instead of managing every user individually.

4. **Use a strong password + MFA**  
   → MFA adds another layer of protection.

5. **Use IAM Roles for AWS services**  
   → Example: `EC2 → IAM Role → S3`

6. **Access Keys = secrets**  
   → If using CLI/SDK, access keys authenticate you. **Never share or expose them.**

7. **Use Credentials Report + Access Advisor**  
   → Review credentials and identify unnecessary/unused access.

8. **Follow Least Privilege**  
   → Give users/services **only the permissions they actually need**.

### 🧠 Memory Card

```text
Root      → Avoid
Users     → One person each
Groups    → Manage permissions
MFA       → Extra protection
Roles     → AWS services
Access Keys → Keep secret
Reports   → Review access
Least Privilege → Minimum required access
```

**Big picture:**  
> **Don't share identities, don't give excessive permissions, and use Roles for AWS workloads.**

-------------

# What is the AWS Shared Responsibility Model?

The **Shared Responsibility Model** answers one basic question:

> **What security does AWS handle, and what security do I, as the customer, have to handle?**

The easiest mental model is:

```text
AWS
↓
SECURITY OF THE CLOUD
↓
Physical infrastructure
Hardware
Data centers
AWS global network
Underlying infrastructure

YOU
↓
SECURITY IN THE CLOUD
↓
Users
IAM permissions
MFA
Data
Configurations
Access
Applications
```

---

## I. 🧠 WHAT IS IT?

AWS provides the infrastructure and services, but **you are responsible for securely configuring and using them**.

So:

> **AWS secures the infrastructure. You secure what you put/configure on that infrastructure.**

This responsibility changes somewhat depending on the service you use, but the basic principle remains.

---

## II. 🎯 WHAT IS AWS RESPONSIBLE FOR?

AWS is responsible for the **security of the cloud**.

For example:

### 1. Physical infrastructure

AWS manages:

```text
Data centers
↓
Physical servers
↓
Networking equipment
↓
Power/cooling
↓
Physical security
```

You don't have to physically secure an AWS data center.

### 2. AWS global network

AWS is responsible for securing the underlying AWS network infrastructure.

### 3. Underlying service infrastructure

AWS is responsible for maintaining the infrastructure that makes AWS services work.

For example, AWS manages the underlying infrastructure for services such as EC2, S3, Lambda, etc.

### 4. AWS compliance

AWS maintains various certifications and compliance programs applicable to its infrastructure and services.

**Important:** AWS being compliant does **not automatically make your application compliant**.

---

# III. 👤 WHAT ARE YOU RESPONSIBLE FOR?

You are responsible for the **security of what you put/configure in AWS**.

For IAM specifically, you are responsible for:

### Users

```text
Who should have an AWS account?
```

You create and manage your IAM users.

### Groups

```text
Which users should belong to which groups?
```

You manage group membership and permissions.

### Roles

```text
Which AWS service/workload should be allowed to access what?
```

You create and configure the appropriate roles.

### Policies

```text
What is this identity allowed to do?
```

You create/manage the policies and permissions.

### MFA

AWS provides MFA functionality.

**You are responsible for enabling/enforcing it for your identities.**

### Access keys

If you use programmatic access:

```text
CLI / SDK
    ↓
Access Keys
```

You are responsible for securely managing them and rotating/replacing them appropriately.

### Permissions

You must make sure users and workloads have **only the permissions they need**.

That's the **Principle of Least Privilege**.

### Monitoring and reviewing access

You need to review:

```text
Who has access?
↓
What permissions do they have?
↓
Are those permissions actually being used?
↓
Should anything be removed?
```

Tools such as **IAM Access Advisor** and **Credentials Report** help with this.

---

# IV. 🏗️ SIMPLE EXAMPLE

Suppose you create an EC2 server.

```text
                AWS
                 │
      ┌──────────┴──────────┐
      │                     │
 AWS responsibility     Your responsibility
      │                     │
 Physical server        EC2 configuration
 Data center            IAM Role
 Network hardware       Security configuration
 AWS infrastructure     Application
                       Data
```

AWS makes sure the **physical server and underlying infrastructure** are secure.

You are responsible for making sure your **EC2 workload and configuration** are secure.

---

# V. ⚠️ VERY IMPORTANT CCP EXAM POINT

Don't memorize:

> "AWS handles security."

That's incomplete.

Memorize:

> **AWS = Security OF the cloud**  
> **Customer = Security IN the cloud**

And remember that **customer responsibility depends on the service**.

For example, with a managed service, AWS manages more of the underlying infrastructure. With something like an EC2 instance, you have more responsibility for the operating system and configuration.

---

# VI. 🔗 IAM EXAMPLE

For IAM, think:

```text
AWS
│
├── Provides IAM service
├── Secures underlying AWS infrastructure
└── Provides IAM capabilities
          │
          ↓
       YOU
          │
          ├── Create users
          ├── Create groups
          ├── Create roles
          ├── Create policies
          ├── Enable/enforce MFA
          ├── Manage access keys
          ├── Grant appropriate permissions
          └── Review access
```

AWS gives you the **security tools**.

You are responsible for **using/configuring those tools correctly**.

---

# VII. 🧠 THE BEST MENTAL MODEL

Imagine AWS gives you a **secure building**.

```text
AWS:
"Here's a secure building."

YOU:
"Okay, who gets keys?"
"Which rooms can they enter?"
"Do they need MFA?"
"Which doors should be locked?"
"Who still has access?"
```

AWS secures the **building**.

You control **who can enter and what they can do inside**.

---

# VIII. 📝 MEMORY CARD

**AWS:** Security **of** the cloud → infrastructure, physical facilities, underlying AWS network.

**Customer:** Security **in** the cloud → identities, permissions, configurations, data, applications.

**IAM:** AWS provides IAM; **you configure and manage your IAM security**.

**CCP exam:** When you see **"Who is responsible?"**, ask:

> **Is this about AWS infrastructure, or how the customer uses/configures it?**


-----------------
