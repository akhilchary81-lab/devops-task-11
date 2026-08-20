# IAM User Setup and Permission Documentation

## Objective

This document explains how a dedicated AWS training identity should be configured and how IAM Users, Groups, Roles, Policies, and permissions work together.

The setup must follow organizational policy and security best practices.

---

# 1. IAM Overview

**IAM (Identity and Access Management)** is used to manage identities and control access to AWS resources.

IAM helps determine:

> **Who can do what action to which AWS resource?**

The main IAM components are:

```text
IAM
 │
 ├── User
 ├── Group
 ├── Role
 └── Policy
        ↓
   Permissions
```

---

# 2. Dedicated Training Identity

A dedicated training identity should be used for AWS training activities according to the organization's AWS account policy.

The AWS root user should not be used for normal daily training activities.

Recommended access structure:

```text
AWS Account
      ↓
     IAM
      ↓
Training Identity
      ↓
IAM Group / Role
      ↓
IAM Policy
      ↓
Least-Privilege Permissions
      ↓
AWS Resources
```

Using a dedicated identity improves:

* Accountability
* Access management
* Permission control
* Security
* Auditing

---

# 3. IAM User

An **IAM User** is an identity that can be used for AWS access.

A user may receive permissions:

* Directly through attached policies, where appropriate.
* Through membership in an IAM group.

For training purposes, the identity should receive only the permissions required for the assigned tasks.

Example:

```text
Training User
      ↓
IAM Group
      ↓
IAM Policy
      ↓
Permissions
```

---

# 4. IAM Group

An **IAM Group** is a collection of IAM users.

Groups make permission management easier because policies can be assigned to a group instead of individually assigning the same permissions to every user.

Example:

```text
AWS Training Group
       │
       ├── Trainee 1
       ├── Trainee 2
       └── Trainee 3
```

The group can receive policies appropriate for the training environment.

---

# 5. IAM Role

An **IAM Role** is an AWS identity with permissions that can be assumed by trusted users, applications, or AWS services.

Roles are commonly used by workloads.

Example:

```text
EC2 Application
       ↓
IAM Role
       ↓
Temporary Credentials
       ↓
Approved AWS Permissions
       ↓
S3 Resource
```

This approach avoids storing long-term AWS credentials directly inside an application or server.

---

# 6. IAM Policy

An **IAM Policy** defines permissions.

Important policy concepts include:

```text
Effect
Action
Resource
```

### Effect

Defines whether a statement allows or denies an action.

Examples:

* Allow
* Deny

### Action

Defines the AWS operation that is affected.

Examples may include actions for reading, creating, modifying, or deleting AWS resources.

### Resource

Defines which AWS resource or resources the policy applies to.

The basic permission question is:

```text
Who
 ↓
Can perform which Action
 ↓
On which Resource
```

---

# 7. Allow and Deny

IAM permissions can include Allow and Deny statements.

```text
IAM Policy
     │
     ├── Allow
     │      ↓
     │   Permitted Actions
     │
     └── Deny
            ↓
       Restricted Actions
```

Permissions should be carefully reviewed to understand what access is actually granted or restricted.

---

# 8. Least Privilege

**Least privilege** means granting only the permissions required to perform a specific task.

Example:

```text
Training Task Requires
S3 Read Access
       ↓
Grant Required S3 Permissions
       ↓
Do Not Grant Full AWS Administrator Access
```

Least privilege helps reduce the security impact of:

* Human mistakes
* Compromised credentials
* Unnecessary access
* Misconfigured applications

---

# 9. AWS Training Identity Permission Review

The trainee should review and document:

* The training identity being used.
* The assigned IAM group or role.
* The policies attached.
* The permissions provided.
* The AWS services required for training.
* Any explicit restrictions or deny policies.
* Whether the permissions follow least privilege.

Sensitive information must not be included in the documentation.

---

# 10. AWS CLI Access

AWS CLI should be configured using the organization's approved authentication method.

The general workflow is:

```text
Training Identity
       ↓
Approved Authentication
       ↓
AWS CLI
       ↓
AWS API Request
       ↓
IAM Permission Evaluation
       ↓
AWS Service
```

Successful authentication does not automatically mean unrestricted AWS access.

IAM permissions still determine whether an action is allowed.

---

# 11. Identity Verification

After configuring AWS CLI access, the active AWS identity should be verified.

The verification process confirms that the CLI is using the expected authentication context.

Concept:

```text
AWS CLI
   ↓
Current Authentication
   ↓
AWS Security Token Service
   ↓
Caller Identity
   ↓
Expected Identity Confirmed
```

This helps prevent accidental operations using the wrong identity or AWS account context.

---

# 12. Credential Security

AWS credentials and secrets must never be exposed in:

* Source code
* Configuration files
* GitHub repositories
* Screenshots
* Documentation
* Public storage
* Logs

If a credential is accidentally exposed, it should be treated as potentially compromised and handled immediately according to the organization's security procedures.

---

# 13. Final IAM Security Model

```text
AWS Account
      ↓
     IAM
      ↓
Dedicated Training Identity
      ↓
Group / Role
      ↓
IAM Policy
      ↓
Least-Privilege Permissions
      ↓
AWS CLI
      ↓
Identity Verification
      ↓
AWS Resources
```

---

# Conclusion

IAM provides the security and access-control foundation for AWS.

Users represent identities, Groups help manage permissions for collections of users, Roles provide temporary permissions to trusted identities and workloads, and Policies define what actions are allowed or denied.

A secure AWS environment should follow:

```text
Dedicated Identity
       +
Least Privilege
       +
Approved Authentication
       +
No Hardcoded Credentials
       +
IAM Roles for Workloads
       +
Identity Verification
       =
Safer AWS Access
```
