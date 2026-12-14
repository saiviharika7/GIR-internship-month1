
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Amazon S3 – Buckets, Storage and Security

## 1. Introduction to Amazon S3

Amazon S3 is an AWS storage service used to save and access files over the internet. It stores data in the form of objects inside buckets.

Some important points discussed in the session:

- Provides high data durability.
- Supports large amounts of data.
- Can be accessed through AWS Console, CLI and APIs.
- Commonly used for backups, images, videos, logs and static websites.
- S3 is an object storage service, not a virtual hard disk.

## 2. Understanding Buckets and Objects

- **Bucket:** A container where files are stored.
- **Object:** The actual file uploaded to S3.
- **Object Key:** The name used to identify a file.
- **Metadata:** Additional information associated with an object.

## 3. Creating an S3 Bucket

### Step 1 – Opening Amazon S3

Opened the AWS Management Console, searched for S3 and selected the service from the results.
<img width="1920" height="1080" alt="Screenshot (47)" src="https://github.com/user-attachments/assets/5965bb07-dc11-476c-844c-9c7c363d8508" />


### Step 2 – Selecting Global Namespace

Opened the S3 bucket creation page again and selected Global Namespace and enter bucket name.
<img width="1920" height="1080" alt="Screenshot (48)" src="https://github.com/user-attachments/assets/d15cded6-aa7e-49cf-b077-cff4e1270526" />


### Step 3 – Configuring Public Access

Reviewed the public access settings and kept Block All Public Access enabled.
<img width="1920" height="1080" alt="Screenshot (49)" src="https://github.com/user-attachments/assets/a04d7cef-5834-4df9-825b-123e5956c78b" />


### Step 14 – Reviewing Versioning and Encryption

Explored the bucket versioning and encryption options before creating the bucket.
<img width="1920" height="1080" alt="Screenshot (51)" src="https://github.com/user-attachments/assets/776f58e1-6c39-4dc5-a132-0ae73393b14e" />


### Step 5 – Completing Bucket Creation

Clicked Create Bucket to finish the process.
<img width="1920" height="1080" alt="Screenshot (52)" src="https://github.com/user-attachments/assets/92d471a8-ca56-4083-ab4c-c6e9aadb631f" />


## 4. Uploading Files to S3

### Step 6 – Opening the Bucket

Opened the newly created bucket and selected the Upload option.
<img width="1920" height="1080" alt="Screenshot (53)" src="https://github.com/user-attachments/assets/9cfcdae7-4f4b-4470-b16d-1684bb923ec0" />


### Step 7 – Selecting a File

Used Add Files to choose a file from the local system.
<img width="1920" height="1080" alt="Screenshot (54)" src="https://github.com/user-attachments/assets/cbdbe855-bcb1-4395-8120-0796304db528" />


### Step 8 – Checking Upload Status

Started the upload and verified the success message displayed by AWS.
<img width="1920" height="1080" alt="Screenshot (55)" src="https://github.com/user-attachments/assets/a4fd065b-345b-4be7-b0f0-5e37c090c4ae" />


## 5. Exploring Permissions and ACL

### Step 9 – Checking Bucket Permissions

Opened the Permissions tab and reviewed the Block Public Access configuration.
<img width="1920" height="1080" alt="Screenshot (56)" src="https://github.com/user-attachments/assets/6e07a173-0685-44f8-acaf-c71698074efc" />


### Step 10 – Exploring Public Access Settings

Opened the Edit option to understand the different public access restrictions.
<img width="1920" height="1080" alt="Screenshot (57)" src="https://github.com/user-attachments/assets/31b76756-1a9e-4e64-871d-90daba302e62" />


### Step 11 – Reviewing Object Ownership

Explored the Object Ownership configuration and the available ACL settings.
<img width="1920" height="1080" alt="Screenshot (58)" src="https://github.com/user-attachments/assets/41d89d6e-2a39-4167-bfd3-f0d5f053d048" />


### Step 12 – Checking ACL Permissions

Opened the ACL section and examined the permissions available for different users and groups.
<img width="1920" height="1080" alt="Screenshot (59)" src="https://github.com/user-attachments/assets/02c974d4-ca38-48d1-b99e-59e2e4f7e304" />


### Step 13 – Saving Permission Changes

Reviewed the selected permissions and saved the configuration.
<img width="1920" height="1080" alt="Screenshot (60)" src="https://github.com/user-attachments/assets/22ad952f-185d-4390-b068-617e21982220" />


### Step 14 – Verifying Object Permissions

Opened the uploaded object and checked its individual permissions.
<img width="944" height="300" alt="image" src="https://github.com/user-attachments/assets/772d0be7-e1bf-4473-967d-d24d9c26accc" />


## 6. Testing Object Access

### Step 15 – Viewing Object Details

Opened the uploaded file and checked its properties, including the Object URL.
<img width="940" height="454" alt="image" src="https://github.com/user-attachments/assets/8de5bdb3-7061-419d-921e-9e67bd3e8fd7" />


### Step 16 – Checking Object URL

access the Object URL
<img width="1920" height="1080" alt="Screenshot (61)" src="https://github.com/user-attachments/assets/fca4d578-3ffa-4201-b157-dbdf00613ee2" />


### Step 17 – viewing object URL

Returned to the S3 bucket list to manage the created bucket.
<img width="1920" height="1080" alt="Screenshot (62)" src="https://github.com/user-attachments/assets/5683da9b-be5f-4d68-b83e-00e9ccaf7a64" />


### Step 18 – Cleaning Up Resources

Reviewed the bucket and its contents as part of the cleanup process.

## 9. Learning Outcomes

- Understood the basics of Amazon S3.
- Learned about buckets, objects and namespaces.
- Practiced creating buckets using different namespace options.
- Explored public access, encryption and versioning.
- Learned how to upload files and check their permissions.
- Understood the importance of securing objects stored in S3.

## Conclusion

Today's session gave me a practical understanding of Amazon S3 and how it is used to store files in AWS. I learned how to create buckets, upload objects and explore different security settings. I also checked object permissions and understood why private files cannot be accessed directly through a public URL.
