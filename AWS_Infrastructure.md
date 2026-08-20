# AWS Infrastructure

## Objective

This document explains the basic AWS infrastructure hierarchy, including AWS, Regions, Availability Zones, and how IAM provides secure access to AWS resources.

---

# 1. What is AWS?

**AWS (Amazon Web Services)** is a cloud computing platform that provides services such as:

* Compute
* Storage
* Databases
* Networking
* Security
* Monitoring
* Application services

AWS allows organizations to use cloud infrastructure without purchasing and maintaining all physical servers and data centers themselves.

Basic concept:

```text
User / Organization
        ↓
       AWS
        ↓
AWS Cloud Services
        ↓
Applications and Resources
```

---

# 2. AWS Global Infrastructure

AWS infrastructure is organized across geographical locations.

The basic hierarchy is:

```text
AWS Global Infrastructure
          ↓
       Region
          ↓
Availability Zones
          ↓
Data Center Infrastructure
```

AWS provides multiple Regions in different geographical areas.

Each Region contains multiple Availability Zones.

---

# 3. What is an AWS Region?

An **AWS Region** is a geographical area containing AWS infrastructure.

Organizations choose a Region based on requirements such as:

* Latency
* Service availability
* Compliance requirements
* Data residency
* Disaster recovery
* Application architecture

Example architecture:

```text
AWS
 │
 ├── Region A
 │     ├── Availability Zone 1
 │     ├── Availability Zone 2
 │     └── Availability Zone 3
 │
 └── Region B
       ├── Availability Zone 1
       ├── Availability Zone 2
       └── Availability Zone 3
```

AWS resources are often created in a selected Region.

---

# 4. What is an Availability Zone?

An **Availability Zone (AZ)** is an isolated infrastructure location within an AWS Region.

A Region contains multiple Availability Zones.

Concept:

```text
AWS Region
    │
    ├── Availability Zone A
    │
    ├── Availability Zone B
    │
    └── Availability Zone C
```

Availability Zones are designed to provide separation and resilience.

Applications can be designed across multiple Availability Zones to improve availability and reduce the impact of failures affecting a single location.

---

# 5. Region and Availability Zone Relationship

The relationship can be explained as:

```text
AWS
 ↓
Region
 ↓
Availability Zones
 ↓
AWS Infrastructure Resources
```

Example:

```text
AWS Region
       │
       ├──────────────┐
       │              │
       ↓              ↓
      AZ 1           AZ 2
       │              │
   Application     Application
   Resources       Resources
```

Using multiple Availability Zones is commonly part of highly available application architecture.

---

# 6. IAM in AWS Infrastructure

AWS resources must be accessed securely.

AWS uses **Identity and Access Management (IAM)** to control authentication and authorization.

IAM helps answer:

> **Who can do what to which AWS resource?**

Basic IAM structure:

```text
AWS Account
     ↓
    IAM
     │
     ├── User
     ├── Group
     ├── Role
     └── Policy
            ↓
       Permissions
            ↓
       AWS Resources
```

---

# 7. IAM and AWS CLI

AWS CLI allows users and approved workloads to interact with AWS services through a command-line environment.

The access workflow is:

```text
User / Workload
       ↓
Authentication
       ↓
IAM Identity
       ↓
IAM Permissions
       ↓
AWS CLI / AWS API Request
       ↓
AWS Service
       ↓
AWS Resource
```

The identity must have the required permissions before an AWS action is allowed.

---

# 8. Complete AWS Infrastructure Flow

The Day 11 infrastructure and access model can be summarized as:

```text
AWS
 │
 ├── Region
 │     │
 │     ├── Availability Zone 1
 │     ├── Availability Zone 2
 │     └── Availability Zone 3
 │
 └── IAM
       │
       ├── User
       ├── Group
       ├── Role
       └── Policy
              ↓
         Permissions
              ↓
           AWS CLI
              ↓
         AWS Resources
```

---

# 9. Key Security Principles

The AWS infrastructure environment should follow these principles:

* Do not use the root user for normal daily work.
* Use dedicated identities according to organizational policy.
* Apply the principle of least privilege.
* Use IAM roles for AWS workloads where appropriate.
* Do not hardcode AWS credentials in source code.
* Do not commit credentials to GitHub.
* Use approved authentication methods.
* Verify the active AWS identity before performing important operations.

---

# Conclusion

AWS provides cloud infrastructure through a global architecture consisting of Regions and Availability Zones.

IAM provides secure control over access to AWS resources through Users, Groups, Roles, and Policies.

Permissions determine which actions an identity can perform on AWS resources. AWS CLI provides a command-line method for interacting with AWS services using an approved authentication context.

Understanding the complete relationship is important for AWS and DevOps work:

```text
AWS Infrastructure
        +
Regions and Availability Zones
        +
IAM Security
        +
Least-Privilege Permissions
        +
AWS CLI
        =
Secure AWS Operations
```

