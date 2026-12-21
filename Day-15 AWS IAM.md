**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** AWS IAM (Identity and Access Management)

# Day 15 – AWS IAM

## 1. Introduction

AWS Identity and Access Management (IAM) is a service provided by Amazon Web Services (AWS) that helps securely control access to AWS resources. It allows administrators to manage users, groups, roles, and permissions.

IAM helps determine **who can access AWS resources and what actions they are allowed to perform**. It provides secure access management and helps protect cloud resources from unauthorized access.

## 2. IAM Users

An IAM User represents an individual person or application that needs access to AWS services.

- Each IAM user has a unique identity.
- Users can have permissions assigned directly or through groups.
- Users can access AWS through the Management Console or programmatic access, depending on their configuration.
- IAM users can be assigned policies to control their access.

## 3. IAM Groups

An IAM Group is a collection of IAM users managed together.

- Groups make permission management easier.
- A single policy can be attached to a group.
- All users in the group receive the permissions assigned to that group.
- Users can belong to multiple groups.

**Example:** A Developers group can contain multiple developers who require similar AWS permissions.

## 4. IAM Policies

IAM Policies are documents that define permissions for users, groups, and roles.

They specify which actions are allowed or denied on particular AWS resources.

A policy generally contains the following elements:

- **Effect:** Specifies whether an action is Allowed or Denied.
- **Action:** Defines the AWS operations that can be performed.
- **Resource:** Specifies the AWS resources to which the permissions apply.
- **Condition:** Defines additional conditions under which permissions are granted or denied.

### Types of IAM Policies

1. **AWS Managed Policies:** Policies created and maintained by AWS.
2. **Customer Managed Policies:** Policies created and managed by AWS account administrators.
3. **Inline Policies:** Policies directly attached to an individual user, group, or role.

## 5. IAM Roles

An IAM Role is an identity that provides temporary permissions to trusted users, applications, or AWS services.

- Roles do not have permanent passwords or access keys like IAM users.
- They provide temporary security credentials.
- Roles can be assigned to AWS services such as EC2.
- They help applications access other AWS services securely.

**Example:** An EC2 instance can use an IAM Role to access an S3 bucket without storing access keys inside the instance.

## 6. Principle of Least Privilege

The Principle of Least Privilege means giving users and services only the minimum permissions required to perform their tasks.

- Avoid granting unnecessary permissions.
- Use specific policies instead of broad permissions.
- Review permissions regularly.
- Follow secure access management practices.

This principle reduces security risks and helps prevent unauthorized access to AWS resources.

## 7. Difference Between IAM Users, Groups, Roles and Policies

| Component | Purpose |
|---|---|
| IAM User | Represents an individual identity. |
| IAM Group | Organizes multiple users and manages their permissions together. |
| IAM Role | Provides temporary permissions to trusted identities or services. |
| IAM Policy | Defines which actions are allowed or denied. |

## 8. Practical Implementation

The following steps describe the practical implementation of AWS IAM.

### Step 1
-Open the AWS Management Console  
-Search for IAM in the AWS services search bar.  
-Open the IAM Dashboard.  
-Navigate to the IAM Users section.    
-Select the option to create a new IAM user.   
<img width="1920" height="1080" alt="Screenshot (212)" src="https://github.com/user-attachments/assets/1f4aa23a-083e-45d2-9216-66e34fe28152" />


### Step 2
Enter username and click next.
<img width="1920" height="1080" alt="Screenshot (213)" src="https://github.com/user-attachments/assets/fd58953b-8284-4429-8790-3491a0263fe5" />


### Step 3
select attach policies directly and click next.
<img width="1897" height="907" alt="Screenshot 2026-12-21 183411" src="https://github.com/user-attachments/assets/04408809-32fa-4273-964b-ad2b19e5da03" />


### Step 4
click create user.
<img width="1876" height="911" alt="Screenshot 2026-12-21 183514" src="https://github.com/user-attachments/assets/c3cc812e-0123-4c98-ba00-f4453d4c4180" />


### Step 5
The user successfully created and displayed with name test.
<img width="1903" height="892" alt="Screenshot 2026-12-21 183624" src="https://github.com/user-attachments/assets/4ad7098b-ead0-4b8b-982f-2d981eacec15" />


### Step 6
Go to roles and click create roles
<img width="1920" height="1080" alt="Screenshot (214)" src="https://github.com/user-attachments/assets/813f4cca-7e58-43c8-b4b1-f9a94b9576b2" />


### Step 7
Select aws account and click next.
<img width="1920" height="1080" alt="Screenshot (215)" src="https://github.com/user-attachments/assets/4afb6d53-525f-4794-ba0c-85858ea64956" />


### Step 8
Select use existing policies and search for s3FullAcces and select and click ext.
<img width="1920" height="1080" alt="Screenshot (216)" src="https://github.com/user-attachments/assets/7d6d08fc-cd38-4907-b6a1-25fb60860f16" />


### Step 9
Give role name and click create.
<img width="1920" height="1080" alt="Screenshot (217)" src="https://github.com/user-attachments/assets/5ba973b4-091f-4216-b362-b6ff03c6f85f" />


### Step 10
Now select the created role and open.
<img width="1901" height="772" alt="Screenshot 2026-12-21 184428" src="https://github.com/user-attachments/assets/5adab225-4902-47b6-9fad-1affcc8b415f" />


### Step 11

<img width="1908" height="790" alt="Screenshot 2026-12-21 184526" src="https://github.com/user-attachments/assets/75c92612-9e45-42f6-b863-710f689fd992" />


### Step 12
Go to IAM user open the created user in permissions in add permissions select create inline policy.
<img width="1912" height="821" alt="Screenshot 2026-12-21 184821" src="https://github.com/user-attachments/assets/ed7a4145-b1be-4bad-9790-b8829c1cc35c" />


### Step 13
select JSON search and STS.
<img width="1896" height="873" alt="Screenshot 2026-12-21 184931" src="https://github.com/user-attachments/assets/6949d298-8044-477f-96a5-c7d44fa0f2f0" />


### Step 14
In read and write select assumerole and click add a resource.
<img width="1890" height="862" alt="Screenshot 2026-12-21 185335" src="https://github.com/user-attachments/assets/6d62e31a-7a50-42f7-8a52-b29b0e55460c" />


### Step 15
In resource type select role and from IAM user copy paste resource ARN and click add resource.
<img width="1858" height="745" alt="Screenshot 2026-12-21 185820" src="https://github.com/user-attachments/assets/b4f98578-97d3-4636-ba58-54489593e0e2" />


### Step 16
In Review and create give policy name and click create policy.
<img width="1920" height="1080" alt="Screenshot (219)" src="https://github.com/user-attachments/assets/6d76b564-eec9-42cf-8c9e-8a04360fc465" />


### Step 17
Policy is created successfully.
<img width="1902" height="857" alt="Screenshot 2026-12-21 190051" src="https://github.com/user-attachments/assets/c4608f15-6427-460a-ac7e-d40e3d951148" />


### Step 18
And we can give others access to aws console and they can perform actions for which we have given permissions.


## 9. Conclusion

AWS IAM is an important security service that helps manage identities and control access to AWS resources. Through IAM users, groups, roles, and policies, administrators can manage permissions effectively. Following the Principle of Least Privilege improves security by ensuring that each identity receives only the permissions necessary to perform its tasks.
