**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** AWS IAM Assume Role, AWS CLI & AWS KMS

# Day 16 & 17 – AWS IAM Assume Role and AWS KMS

## 1. Introduction

In these sessions, I learned about AWS IAM Assume Role, AWS Command Line Interface (CLI), and AWS Key Management Service (KMS).

IAM Assume Role provides temporary access to AWS resources using roles. AWS CLI allows users to interact with AWS services through commands in a terminal. AWS KMS helps create and manage encryption keys to protect sensitive data.

## 2. AWS IAM Assume Role

IAM Assume Role allows an IAM user to temporarily access AWS resources by assuming an IAM role.

The important concepts are:

- **IAM Role:** An identity with a specific set of permissions.
- **Trust Policy:** Defines who is allowed to assume the role.
- **Permission Policy:** Defines what actions can be performed after assuming the role.
- **AWS STS:** Security Token Service that provides temporary security credentials.
- **sts:AssumeRole:** Permission required to request access to a role.

### Working Process

1. An IAM user requests to assume a role.
2. AWS checks the user's permission and the role's trust policy.
3. AWS STS generates temporary credentials.
4. The user uses those credentials to access permitted AWS resources.

## 3. AWS CLI (Command Line Interface)

AWS CLI is a command-line tool that allows users to manage and interact with AWS services directly from a terminal.

Instead of opening the AWS Management Console and performing every operation manually, we can use commands to perform different tasks.

**Some commonly used AWS CLI commands:**

```bash
aws --version
```
Checks the installed AWS CLI version.

```bash
aws configure
```
Configures AWS CLI credentials and default settings.

```bash
aws sts get-caller-identity
```
Displays information about the currently configured AWS identity.

```bash
aws iam list-users
```
Lists IAM users in the account.

```bash
aws s3 ls
```
Lists available S3 buckets.

AWS CLI is useful for automation, scripting, and managing AWS resources efficiently.

## 4. AWS KMS (Key Management Service)

AWS KMS is a managed service used to create and manage cryptographic keys for encryption and decryption.

Encryption converts readable data into an unreadable format, while decryption converts it back into its original form.

### Types of Encryption

- **Symmetric Encryption:** Uses the same key for encryption and decryption.
- **Asymmetric Encryption:** Uses a public and private key pair.

### Types of KMS Keys

- **AWS Managed Keys:** Created and managed by AWS for supported services.
- **Customer Managed Keys:** Created and managed by customers, providing greater control over permissions and configuration.

### Key Policies

Key policies define who can access and manage a KMS key and which operations they can perform, such as encryption and decryption.

## 5. Practical Implementation

### Part A – AWS IAM Assume Role and AWS CLI

**Step 1:** Open the AWS Management Console and navigate to IAM.

**Step 2:** Create an IAM user or select an existing IAM user.

**Step 3:** Navigate to the Roles section.

**Step 4:** Create a new IAM role.

**Step 5:** Configure the trusted entity for the role.

**Step 6:** Configure the trust policy to allow the required IAM user from the same AWS account to assume the role.

**Step 7:** Attach the required permission policy to the role.

**Step 8:** Create the role and note its Role ARN.

**Step 9:** Open the IAM user permissions and grant permission for the `sts:AssumeRole` action on the created role.

**Step 10:** Install and configure AWS CLI.

**Step 11:** Verify the AWS CLI installation.

```bash
aws --version
```

**Step 12:** Configure the AWS CLI credentials and region.

```bash
aws configure
```

**Step 13:** Check the current AWS identity.

```bash
aws sts get-caller-identity
```

**Step 14:** Use the Assume Role command to request temporary credentials.

```bash
aws sts assume-role \
  --role-arn "arn:aws:iam::<account-id>:role/<role-name>" \
  --role-session-name "MySession"
```

**Step 15:** Verify the assumed role identity using the temporary credentials.

```bash
aws sts get-caller-identity
```

### Part B – AWS KMS

**Step 16:** Open AWS Management Console and search for Key Management Service (KMS).

**Step 17:** Navigate to Customer managed keys and select Create key.

**Step 18:** Select the required key type and configuration.

**Step 19:** Configure the key administrators and key users.

**Step 20:** Review the configuration and create the KMS key.

**Step 21:** Open the created key and examine its key policy and configuration details.

**Step 22:** Use AWS CLI to view available KMS keys.

```bash
aws kms list-keys
```

**Step 23:** View the details of a particular KMS key.

```bash
aws kms describe-key --key-id <key-id>
```

**Step 24:** Perform the required encryption and decryption operations using the created key.

**Step 25:** Verify the key details and permissions.

## 6. Conclusion

In these sessions, I learned how IAM Assume Role provides temporary access using AWS STS and how AWS CLI helps manage AWS services through commands. I also understood the basics of encryption, KMS keys, and key policies. These concepts are useful for managing access securely and protecting sensitive data in AWS.

