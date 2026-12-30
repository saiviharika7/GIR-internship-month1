**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** AWS Lambda

# Day 27 – AWS Lambda

## Introduction

AWS Lambda is a serverless computing service provided by Amazon Web Services (AWS). It allows us to run code without managing or maintaining servers.

We can upload our code to Lambda and configure it to execute whenever a specific event occurs. AWS automatically manages the infrastructure, scaling, and execution of the code.

## What is AWS Lambda?

AWS Lambda is an event-driven service that executes code in response to events. The code runs inside a Lambda function, which can be written in languages such as Python, Java, Node.js, and others.

For example, a Lambda function can perform calculations, process uploaded files, or respond to API requests.

## Key Features of AWS Lambda

- **Serverless Execution:** No need to create or manage servers.
- **Automatic Scaling:** Automatically handles requests based on workload.
- **Event-Driven:** Executes code when triggered by an event.
- **Pay-per-Use:** Charges are based on requests and execution duration, subject to AWS pricing and free-tier limits.
- **Multiple Languages:** Supports different programming languages and runtimes.

## Important Components

- **Lambda Function:** The code that performs a specific task.
- **Runtime:** The programming language environment used to execute the function.
- **Handler:** The function that AWS Lambda calls when the function is invoked.
- **Event:** The input data passed to the Lambda function.
- **Trigger:** An event or service that invokes the Lambda function.
- **Execution Role:** IAM role that provides the required permissions to the function.

## Working of AWS Lambda

1. Create a Lambda function in the AWS Management Console.
2. Select the required runtime and configure the function.
3. Write or upload the code.
4. Configure a test event or trigger.
5. Invoke the function.
6. View the execution result and logs.

## Advantages of AWS Lambda

- Reduces server management.
- Supports automatic scaling.
- Helps build event-driven applications.
- Integrates with other AWS services.
- Suitable for small tasks and backend operations.

## Practical Implementation

**Step 1:** 
- Open the AWS Management Console.    
- Search for AWS Lambda and open the service.    
- Navigate to the Functions section.    
- Click on Create function.     
  
<img width="1920" height="1080" alt="day27-start" src="https://github.com/user-attachments/assets/560e295b-7c3c-4e2a-96f4-d4f8e0c8fc79" />

#

**Step 2:** 
- Enter the Lambda function name.

<img width="1920" height="1080" alt="Screenshot (222)" src="https://github.com/user-attachments/assets/9d1143ca-a603-4872-b9ee-f8159e146366" />

#

**Step 3:** 
- Choose the required runtime (Python).
- Click Create function.

<img width="1920" height="1080" alt="Screenshot (223)" src="https://github.com/user-attachments/assets/ba205ba7-3a28-4747-aea8-90fd02c4e383" />

#

**Step 4:** 
- Open the newly created Lambda function.
- Navigate to the Code section.
- Write the required Python code.
  
<img width="1885" height="776" alt="Screenshot 2026-12-28 202428" src="https://github.com/user-attachments/assets/dbb0650a-830b-4085-b722-c42162d5b75f" />

#

**Step 5:** 
- Save and deploy the code.

<img width="351" height="552" alt="Screenshot 2026-12-28 202455" src="https://github.com/user-attachments/assets/295a12c2-7edb-4631-aa95-1cc170685108" />

#

**Step 6:** 
- Open the Test section.     
- Create a new test event.
  
<img width="1920" height="1080" alt="Screenshot (226)" src="https://github.com/user-attachments/assets/f990a902-e17d-4d4f-9460-640e20e1f98d" />

#

**Step 7:** 
- Enter the required event data in JSON format.
  
<img width="1920" height="1080" alt="Screenshot (227)" src="https://github.com/user-attachments/assets/619890e8-6a64-415f-9e93-e3d75b1ec959" />

#

**Step 8:** 
- Click the Save and Test button to execute the function.

<img width="1920" height="1080" alt="Screenshot (228)" src="https://github.com/user-attachments/assets/f755bdcc-5b47-4854-bbb7-f74724c9f469" />

#

**Step 9:** 
- Check the execution result.
  
<img width="1920" height="1080" alt="Screenshot (229)" src="https://github.com/user-attachments/assets/77c78dd1-a0b3-4585-917b-6b2aae134951" />

#

**Step 10:** 
- Open the Monitor section and check the logs.

<img width="1920" height="1080" alt="Screenshot (230)" src="https://github.com/user-attachments/assets/56f8ad68-f200-462e-9652-5695914b54fa" />

#

**Step 11:** 
- Go to configuration and select function URL, click edit.

<img width="1920" height="1080" alt="Screenshot (233)" src="https://github.com/user-attachments/assets/26f5fd45-98ae-4144-8673-6b037a10ce5b" />

#

**Step 12:** 
- Select Auth Type as None.
  
<img width="1920" height="1080" alt="Screenshot (234)" src="https://github.com/user-attachments/assets/ee25605f-f10a-4c27-b176-84ee9246cb97" />

#

**Step 13:**
-Function URL will be generated.
<img width="1920" height="1080" alt="Screenshot (235)" src="https://github.com/user-attachments/assets/f32fd6e8-6401-4f1d-938e-6295991e9b82" />
<img width="1920" height="1080" alt="Screenshot (236)" src="https://github.com/user-attachments/assets/9c73a9a2-86f5-48f0-8ba0-0536a0931ea6" />

#

**Step 14:**
- Task to compute basic calci.

<img width="1920" height="1080" alt="Screenshot (239)" src="https://github.com/user-attachments/assets/1eceaf65-8882-48a3-b4ef-dbda891f6701" />

#

<img width="1920" height="1080" alt="Screenshot (240)" src="https://github.com/user-attachments/assets/3403f6c6-9bc9-49d6-a977-2d1d5fe2fd1f" />

#

<img width="1920" height="1080" alt="Screenshot (241)" src="https://github.com/user-attachments/assets/8f485cfa-a302-4d5d-9d53-bf3665b8b0ec" />

#

<img width="1920" height="1080" alt="Screenshot (242)" src="https://github.com/user-attachments/assets/2bb97ff6-6038-4f23-9f11-04d856865abe" />

#

<img width="1920" height="1080" alt="Screenshot (243)" src="https://github.com/user-attachments/assets/ffdbec79-5df8-46fb-9de8-eb08eb6a731e" />

#

<img width="1920" height="1080" alt="Screenshot (244)" src="https://github.com/user-attachments/assets/ef6af85f-a77b-4863-8441-92c0dc0b5529" />

#

<img width="1542" height="583" alt="Screenshot 2026-12-28 215634" src="https://github.com/user-attachments/assets/bf00f9f6-730d-41b6-8b61-1584bcfeb72a" />

#

<img width="1920" height="1080" alt="day27-end" src="https://github.com/user-attachments/assets/1f76b65d-85bf-45cb-a280-c58d84d6844b" />


## Conclusion

AWS Lambda makes it easier to execute code without managing servers. It is useful for automating tasks, processing events, and building scalable applications using AWS services.

---

