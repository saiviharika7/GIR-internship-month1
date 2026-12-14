# Day 4 – AWS VPC and EC2

**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topics:** Amazon VPC, Subnets, Route Tables and EC2

## 1. Introduction to Amazon VPC

Amazon VPC (Virtual Private Cloud) allows us to create a private network within AWS. It helps us manage network resources and control communication between them.

Some important concepts:
- **VPC:** A logically isolated network in AWS.
- **Subnet:** A smaller network created inside a VPC.
- **Internet Gateway:** Allows communication between a VPC and the internet.
- **Route Table:** Controls where network traffic is directed.

## 2. Practical Implementation

### Activity 1 – Creating a VPC

**Step 1:** Clicked on Create VPC and selected the VPC only option.

<img width="1756" height="870" alt="Screenshot 2026-12-14 182822" src="https://github.com/user-attachments/assets/36e422fa-3f5f-4575-a71b-37fda6ff7421" />


**Step 2:** Entered a name for the VPC and configured the IPv4 CIDR block.

<img width="1920" height="1080" alt="Screenshot (63)" src="https://github.com/user-attachments/assets/76d4031e-9329-4994-abc6-7c2e712c5dd5" />


**Step 3:** Reviewed the remaining settings and created the VPC.

<img width="1920" height="1080" alt="Screenshot (64)" src="https://github.com/user-attachments/assets/a390e166-a180-4f5f-92dd-9c3bf98accf7" />


**Step 4:** Verified that the newly created VPC was available in the VPC dashboard.

<img width="1920" height="1080" alt="Screenshot (65)" src="https://github.com/user-attachments/assets/d94c53eb-6cef-4dbb-a48a-56ba61b02580" />


### Activity 2 – Creating an Internet Gateway

**Step 6:** Opened Internet Gateways from the VPC navigation panel and Selected Create Internet Gateway.

<img width="1920" height="1080" alt="Screenshot (68)" src="https://github.com/user-attachments/assets/7adb041f-62dd-4e9d-a85c-b3055054897f" />

**Step 7:** Enter a name for Internet Gateway.

**Step 8:** Created the Internet Gateway and opened its details.

<img width="1920" height="1080" alt="Screenshot (69)" src="https://github.com/user-attachments/assets/666f6404-3257-4038-8cf7-3471371e6665" />

**Step 9:** Selected the Attach to VPC option and chose the VPC created earlier.

<img width="1920" height="1080" alt="Screenshot (70)" src="https://github.com/user-attachments/assets/8474406f-e1bc-4e18-a319-3702b055e93e" />

**Step 10:** Attached the Internet Gateway and verified its status.

<img width="1920" height="1080" alt="Screenshot (71)" src="https://github.com/user-attachments/assets/d872b5d6-bc44-4497-bfab-ab4061d694e1" />


### Activity 3 – Creating Subnets

**Step 11:** Navigated to the Subnets section and selected Create Subnet.

<img width="1920" height="1080" alt="Screenshot (72)" src="https://github.com/user-attachments/assets/55a57507-fc38-4cd0-a52b-a68e9e563db8" />

**Step 12:** Selected the previously created VPC.

**Step 13:** Entered the subnet name, selected the Availability Zone and provided the IPv4 CIDR block.

<img width="1920" height="1080" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/8cfc1be8-2cb2-48d4-a9b2-98ef5f2ea04b" />

**Step 14:** Used Add new subnet to configure additional subnets.

<img width="1920" height="1080" alt="Screenshot (76)" src="https://github.com/user-attachments/assets/e015cc1e-57de-415c-a04a-2972b1de2c64" />

**Step 15:** Created the required public and private subnets.

<img width="1920" height="1080" alt="Screenshot (77)" src="https://github.com/user-attachments/assets/635956dc-b1bf-4086-887e-6a3b7f9e87f3" />

**Step 16:** Verified that all the created subnets appeared in the subnet list.

<img width="1920" height="1080" alt="Screenshot (78)" src="https://github.com/user-attachments/assets/0a71e501-a74b-4b5c-af06-780292b87edb" />

### Activity 4 – Creating Route Tables

**Step 17:** Opened the Route Tables section from the VPC dashboard.

<img width="1920" height="1080" alt="Screenshot (79)" src="https://github.com/user-attachments/assets/99db4a7d-a387-4e74-a33b-3c521f0bdf2c" />

**Step 18:** Selected Create Route Table and entered a name.

<img width="1920" height="1080" alt="Screenshot (80)" src="https://github.com/user-attachments/assets/d8acdec1-08af-4b5a-9e3d-772117cdbf5f" />


**Step 19:** Associated the route table with the created VPC.

<img width="1920" height="1080" alt="Screenshot (81)" src="https://github.com/user-attachments/assets/09dc9948-d880-4d48-8b55-5f9686609775" />


**Step 20:** Created the route table and checked its details.

<img width="1920" height="1080" alt="Screenshot (82)" src="https://github.com/user-attachments/assets/ffee1039-a34e-413f-a9b5-8468afdb6715" />


### Activity 5 – Configuring Routes

**Step 21:** Selected the newly created route table and opened the Routes tab.

**Step 22:** Clicked Edit Routes to modify the routing configuration.

<img width="1920" height="1080" alt="Screenshot (83)" src="https://github.com/user-attachments/assets/0be5f604-2fbe-4de9-911d-785a294dcf93" />


**Step 23:** Added a route for internet traffic and selected the Internet Gateway as the target.

<img width="1920" height="1080" alt="Screenshot (84)" src="https://github.com/user-attachments/assets/ca6ed7af-23f4-47f4-b91b-dae38b228407" />


**Step 24:** Saved the route changes and verified that the route was active.

<img width="1920" height="1080" alt="Screenshot (85)" src="https://github.com/user-attachments/assets/d186a825-29d4-42f7-9ac0-a6ff011d1f13" />


### Activity 6 – Subnet Associations

**Step 25:** Opened the Subnet Associations tab in the route table.

**Step 26:** Selected Edit Subnet Associations.

<img width="1920" height="1080" alt="Screenshot (86)" src="https://github.com/user-attachments/assets/6c1f1135-f785-4db2-ad47-1ab533797daf" />


**Step 27:** Chose the required subnets from the available subnet list.

<img width="1920" height="1080" alt="Screenshot (87)" src="https://github.com/user-attachments/assets/555c83b9-51ff-460a-94ac-60086d5f5fcc" />


**Step 28:** Saved the associations and checked whether the selected subnets were displayed correctly.

<img width="1920" height="1080" alt="Screenshot (88)" src="https://github.com/user-attachments/assets/404a6a9e-393c-445e-abfa-d135010f6f95" />


## 3. Launching an EC2 Instance

### Activity 7 – Opening EC2

**Step 29:** Searched for EC2 in the AWS Console and opened the service.

<img width="1920" height="1080" alt="Screenshot (89)" src="https://github.com/user-attachments/assets/3db7a220-d9a3-4902-96d8-3554309404f1" />


**Step 30:** Selected Launch Instance from the EC2 dashboard.

<img width="1920" height="1080" alt="Screenshot (90)" src="https://github.com/user-attachments/assets/644cb5e1-e571-4074-9cbe-6ec7e7c1b549" />


### Activity 8 – Configuring the Instance

**Step 31:** Entered a name for the EC2 instance.

**Step 32:** Selected an operating system image from the available AMIs.

<img width="1920" height="1080" alt="Screenshot (91)" src="https://github.com/user-attachments/assets/47a7c59a-faf9-4497-a04f-ac06357e6d6f" />


**Step 33:** Chose the required instance type.

**Step 34:** Selected an existing key pair for connecting to the instance.

<img width="1920" height="1080" alt="Screenshot (92)" src="https://github.com/user-attachments/assets/101923a6-0f1a-4d0a-bdf7-73f910932744" />


### Activity 9 – Network Configuration

**Step 35:** Opened the Network Settings section and selected Edit.

**Step 36:** Selected the previously created VPC and the required subnet.

**Step 37:** Configured Auto-assign Public IP as enabled.

**Step 38:** Reviewed the security group and inbound traffic settings.

<img width="1920" height="1080" alt="Screenshot (93)" src="https://github.com/user-attachments/assets/65e6817a-9e67-4642-9de0-b4075e519285" />

### Activity 10 – Storage and Launch

**Step 39:** Checked the storage configuration and reviewed the instance summary.

**Step 40:** Clicked Launch Instance to start the EC2 instance.

<img width="1920" height="1080" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/456c9660-e048-4426-a0aa-445c4b3b451c" />

**Step 41:** Verified the successful launch message and checked the instance status.

<img width="1920" height="1080" alt="Screenshot (95)" src="https://github.com/user-attachments/assets/24f31126-f81c-4b9e-ba67-bc487c4b412f" />


### Activity 11 – Connecting to the Instance

**Step 42:** Selected the running EC2 instance and opened the Connect option.

<img width="1920" height="1080" alt="Screenshot (96)" src="https://github.com/user-attachments/assets/5669beb3-1d1e-415b-a10f-cacc7946e849" />

**Step 43:** Viewed the EC2 Instance Connect details and connection instructions.

<img width="1920" height="1080" alt="Screenshot (97)" src="https://github.com/user-attachments/assets/35055bad-3d46-45bc-989b-8c1e3f8da60f" />

<img width="1920" height="1080" alt="Screenshot (98)" src="https://github.com/user-attachments/assets/35f513f0-beca-47b1-9d2e-fc2ca1d27da3" />



## 4. Learning Outcomes

- Understood the purpose of Amazon VPC.
- Learned how to create VPCs and subnets.
- Explored Internet Gateways and route tables.
- Practiced configuring routes and subnet associations.
- Learned how to launch and configure an EC2 instance.
- Understood the basic steps involved in connecting to an instance.

## Conclusion

The Day 4 session helped me understand how networking works in AWS. I gained practical experience in creating a VPC, configuring subnets, attaching an Internet Gateway and managing route tables. I also learned how to launch an EC2 instance and explore its connection settings.
