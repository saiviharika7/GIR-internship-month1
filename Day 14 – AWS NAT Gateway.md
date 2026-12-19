**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:**  SonarQube: Code Quality Analysis    

# Day 14 – AWS NAT Gateway

## 1. Introduction

A NAT Gateway (Network Address Translation Gateway) is an AWS service that allows resources in a private subnet to access the internet or other external services without allowing direct incoming internet connections to those resources.

It helps private EC2 instances download updates, access external APIs, and communicate with internet services while keeping them inaccessible through direct public internet connections.

## 2. What is a VPC?

A Virtual Private Cloud (VPC) is a logically isolated virtual network in AWS where we can launch and manage AWS resources such as EC2 instances.

It allows us to configure IP address ranges, subnets, route tables, and gateways according to our networking requirements.

## 3. Public Subnet

A public subnet is a subnet that has a route to an Internet Gateway through its associated route table.

Resources in a public subnet can communicate with the internet when they have the required public IP address and security group and network ACL permissions.

## 4. Private Subnet

A private subnet is a subnet that does not have a direct route to an Internet Gateway.

Resources inside a private subnet are not directly accessible from the public internet. They can use a NAT Gateway to initiate outbound internet connections.

## 5. Internet Gateway (IGW)

An Internet Gateway is an AWS component that allows communication between resources in a VPC and the public internet.

It is attached to a VPC and is generally used by resources in public subnets.

## 6. NAT Gateway

A NAT Gateway allows instances in private subnets to initiate connections to the internet without exposing those instances to direct inbound internet connections.

It is created in a public subnet and uses an Elastic IP address for internet communication.

## 7. Elastic IP

An Elastic IP is a static public IPv4 address provided by AWS. It can be associated with a NAT Gateway to provide a consistent public IP address for outbound communication.

## 8. Route Tables

A route table contains rules that determine where network traffic from a subnet should be directed.

In this practical:

- **Public Route Table:** Uses the Internet Gateway as the target for internet-bound traffic.
- **Private Route Table:** Uses the NAT Gateway as the target for internet-bound traffic.

## 9. Internet Gateway vs NAT Gateway

| Internet Gateway | NAT Gateway |
|---|---|
| Allows communication between a VPC and the internet. | Allows private subnet resources to access the internet. |
| Used by public subnets. | Used by private subnets. |
| Attached to a VPC. | Created inside a public subnet. |
| Supports inbound and outbound internet communication when routing and security rules allow it. | Provides outbound connectivity for private resources. |

## 10. Practical Implementation

### Step 1: Creating a VPC

Opened the AWS VPC console and created a new Virtual Private Cloud (VPC). This VPC acts as the main network environment for the public and private resources.

<img width="1920" height="1080" alt="Screenshot (167)" src="https://github.com/user-attachments/assets/4bfcc99d-0d2a-40a2-aeab-86aff2ec8cee" />


### Step 2: Creating an Internet Gateway

Created an Internet Gateway from the VPC console. It is required to establish internet connectivity for resources in the public subnet.


<img width="1920" height="1080" alt="Screenshot (168)" src="https://github.com/user-attachments/assets/4c592a06-7715-40c7-aa4d-b459fc9b51ea" />


### Step 3: Attaching Internet Gateway to VPC

Attached the newly created Internet Gateway to the VPC so that the VPC could communicate with the internet through it.


<img width="1920" height="1080" alt="Screenshot (169)" src="https://github.com/user-attachments/assets/e1467804-4f17-461c-9ff6-5ae0bd3dc3a0" />


### Step 4: Creating a Public Subnet

Created a public subnet inside the VPC. This subnet is intended to host resources that require direct internet connectivity.


<img width="1920" height="1080" alt="Screenshot (170)" src="https://github.com/user-attachments/assets/728bedbc-b094-4682-bcbe-88868555414e" />


### Step 5: Creating a Private Subnet

Created another subnet inside the same VPC to host resources that should not have direct internet access.


<img width="1920" height="1080" alt="Screenshot (171)" src="https://github.com/user-attachments/assets/af2d6680-9487-42c5-accd-17335563d61c" />


### Step 6: Creating a Public Route Table

Created a separate route table for the public subnet to control its network traffic.

<img width="1920" height="1080" alt="Screenshot (172)" src="https://github.com/user-attachments/assets/ac44504b-6c31-4ce1-8d1a-84d6026c3d64" />


### Step 7: Configuring the Public Route Table

Added a route with the Internet Gateway as the target to allow internet-bound traffic from the public subnet.


<img width="1920" height="1080" alt="Screenshot (173)" src="https://github.com/user-attachments/assets/4f87f037-7436-43b0-9600-df11a3a3642a" />

### Step 8: Associating the Public Subnet

Associated the public subnet with the public route table so that the subnet could use the configured Internet Gateway route.


<img width="1920" height="1080" alt="Screenshot (174)" src="https://github.com/user-attachments/assets/658e1436-3ede-4602-b070-1e4bcf8e586c" />


### Step 9: Creating a Private Route Table

Created a separate route table for the private subnet. This route table is used to control traffic from private resources.


<img width="1920" height="1080" alt="Screenshot (175)" src="https://github.com/user-attachments/assets/619ab9d1-d021-4e78-8aa8-833177ea2990" />


### Step 10: Creating a NAT Gateway

Created a NAT Gateway in the public subnet and allocated an Elastic IP address to it. The NAT Gateway provides outbound internet connectivity to resources in the private subnet.


<img width="1920" height="1080" alt="Screenshot (178)" src="https://github.com/user-attachments/assets/06362fb9-126d-4eee-a520-5ec9450fede1" />


### Step 11: Configuring the Private Route Table

Added a route in the private route table with the NAT Gateway as the target. This allows private subnet resources to send internet-bound traffic through the NAT Gateway.


<img width="1920" height="1080" alt="Screenshot (179)" src="https://github.com/user-attachments/assets/9af3cf4f-1195-4d83-9d95-0432c6d53b7d" />


### Step 12: Associating the Private Subnet

Associated the private subnet with the private route table so that the resources inside it could use the NAT Gateway route for outbound internet connectivity.



### Step 13: Launching a Public EC2 Instance

Created an EC2 instance inside the public subnet. This instance was used to verify public subnet connectivity and to connect to the private instance.


<img width="1920" height="1080" alt="Screenshot (180)" src="https://github.com/user-attachments/assets/be5c1d7a-964a-4e41-bd01-65df9c6e8bb0" />


<img width="1920" height="1080" alt="Screenshot (181)" src="https://github.com/user-attachments/assets/cbc576f2-05e3-4cad-a21a-e9841b5eaf01" />


### Step 14: Launching a Private EC2 Instance

Created another EC2 instance inside the private subnet. This instance was configured to use the NAT Gateway for outbound internet connectivity.


<img width="1920" height="1080" alt="Screenshot (182)" src="https://github.com/user-attachments/assets/88c071ff-fb71-435b-837f-98362289f2a8" />


<img width="1920" height="1080" alt="Screenshot (183)" src="https://github.com/user-attachments/assets/e48a7cdc-d89d-43f8-b7af-3f55740d6898" />



### Step 15: Connecting to the Public EC2 Instance

Opened Git Bash and connected to the public EC2 instance using the PEM key. After successful connection, the Ubuntu terminal was displayed with the private IP address `10.0.0.124`.


### Step 16: Testing Internet Connectivity from Public EC2

Executed the `ping google.com` command from the public EC2 instance. The successful response confirmed that the public instance could access the internet.

**Command:**
```bash
ping google.com
```


<img width="1920" height="1080" alt="Screenshot (186)" src="https://github.com/user-attachments/assets/d96d3975-c0bc-43fe-af59-dfeca3b03949" />


### Step 17: Preparing the PEM Key for Private EC2 Connection

Opened another Git Bash terminal and used the following commands to view, create, and check the permissions of the PEM key file.

**Commands:**
```bash
cat AWS.pem
nano AWS.pem
ls -l AWS.pem
```

The key content was copied into the file so it could be used to establish an SSH connection to the private EC2 instance.


<img width="1920" height="1080" alt="Screenshot (187)" src="https://github.com/user-attachments/assets/be6d51ab-039e-455f-923c-32fef2623f9c" />


<img width="1920" height="409" alt="A" src="https://github.com/user-attachments/assets/51614f61-cb7d-43ae-9957-5fd5850701f6" />


### Step 18: Connecting to the Private EC2 Instance

Used the PEM key to establish an SSH connection to the private EC2 instance. After connecting successfully, the Ubuntu terminal displayed the private IP address `10.0.0.140`.


<img width="1769" height="688" alt="C" src="https://github.com/user-attachments/assets/739d3e9e-2261-4b7f-a7c2-d73725243c0c" />


### Step 19: Testing Internet Connectivity from Private EC2

Executed the `ping google.com` command from the private EC2 instance. The successful response demonstrated that the private instance could access the internet through the NAT Gateway.

**Command:**
```bash
ping google.com
```


<img width="1920" height="1080" alt="Screenshot (189)" src="https://github.com/user-attachments/assets/ec28e3cf-d652-4ef5-a951-031bfd19dac2" />


## 11. How the Network Works

The network configuration created during this practical can be understood as follows:

**Public EC2 Instance:**

Internet → Internet Gateway → Public Subnet → Public EC2 Instance

**Private EC2 Instance:**

Private EC2 Instance → Private Route Table → NAT Gateway → Internet Gateway → Internet

The NAT Gateway allows the private EC2 instance to initiate outbound internet connections while preventing unsolicited inbound connections from the internet.

## 12. Conclusion

In this session, I learned how to configure AWS networking using a VPC, public and private subnets, Internet Gateway, NAT Gateway, Elastic IP, and route tables. I created separate public and private EC2 instances and tested their internet connectivity.

The practical helped me understand how a NAT Gateway provides outbound internet access to private subnet resources while maintaining network isolation and improving security.
