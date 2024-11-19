## What has been done in Iteration 3? ![Static Badge](https://img.shields.io/badge/DONE%20BY:-MÓNICA%20NOVILLO-pink)
The **Functional Requirement 5** has been mapped to **Use Case 5**, defined at [Iteration #0 FR5](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#data-owners). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of **Elaboration Phase**, it means it is being developed one of the most critical use cases. In this case, we will be writing into the Data Base.

## Index
1. [Requirements](#requirements)
2. [Analysis](#analysis)
3. [Design](#design)
4. [Implementation](#implementation)
5. [Testing](#testing)

> ⚠️**Note 1:** Initially, we did not create two different `.vpp` files for the client and server applications, which was incorrect since they are separate applications. By the end of the **Elaboration Phase**, these files were divided as we realized about our error.

> ⚠️**Note 2:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separaed `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.

> ⚠️**Note 3:** On the screenshots found on each iteration from **Elaboration Phase**, it can be seen different names for each system on client side. This is wrong, as they must be the same as they all belong to a single system.

## Requirements
![image](https://github.com/user-attachments/assets/32276763-9825-472b-8d3b-d28579901193)

This phase includes the development of the following tasks on our `.vpp`: 
* **Textual Analysis** of the Use Case. This will be exactly the same for client and server application:
![image](https://github.com/user-attachments/assets/4ece8453-83b1-4f20-9f6f-a8fd96f66c06)
> ⚠️**Note 4:** The same Textual Analysis was conducted for both the client and the server, which was incorrect as the "System Client" actor is specific to the server.

* **Use Case Diagram**
    - Client Application:

      ![image](https://github.com/user-attachments/assets/8171b94c-e058-45d6-8dda-7e6330a2075c)

    - Server Application:

      ![image](https://github.com/user-attachments/assets/a198f43c-4823-4bd2-bf0d-f8f53662ed85)

* **Basic Workflow**: 
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/09f22b49-1061-485b-b04c-7b568f0eca3a)


    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/a7e8f6f5-6b68-48bc-b533-7f54e82a090b)

## Analysis
![image](https://github.com/user-attachments/assets/97abdf42-bee5-4c62-b4f2-20aa216cd2a2)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Class Diagram**: 
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/5540602a-958b-4a78-9151-cd664fa1878e)


    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/0ef3e915-10ae-4603-b888-16cda840d9a2) 

* **Dynamic View's** Communication Diagram:  
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/13fcb950-2e5e-4a29-9431-266e368b96fc)


    - Server Application:
       
  
      ![image](https://github.com/user-attachments/assets/a4f67395-931f-4995-9b00-2dd82b0b7c99) 

## Design
![image](https://github.com/user-attachments/assets/57ab68a8-6bc2-416b-a772-e4f4e81f1614)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Design Class Diagram**: 
    - Client Application:
      
      ![image](https://github.com/user-attachments/assets/daea474c-9558-4b5f-8357-6541333be9a9)

    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/29b86ba2-3972-4b25-b41a-954f61a49b29) 

* **Dynamic View's** Communication Diagram:  
    - Client Application:
    
      ![image](https://github.com/user-attachments/assets/6255ae22-23aa-411a-b280-c4038d235fda)

    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/dd287072-379f-4aca-998e-0d3fd38e3a78)  

## Implementation
![image](https://github.com/user-attachments/assets/89dab9d0-eb5f-4971-8cb8-3c3b9c5138e7)

On this phase the diagram's methods and classes will be generated in Eclipse by applying **Forwarding Engineering**: 
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/70e8a0a2-2636-4e27-91d5-263f9f21563d)

* Server Application:
    
  ![image](https://github.com/user-attachments/assets/24d51d50-c0e5-4bbd-9a62-a42f0bf39466) 

## Testing
![image](https://github.com/user-attachments/assets/0c00a42a-6a3e-4a7b-a61d-be740706fb21)

On this phase the implemented code will be tested making use of unitary tests:
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/e9309709-38b4-4f5d-bbb0-ba82f135a2c3)

* Server Application:
         
  ![image](https://github.com/user-attachments/assets/d25e06c5-8487-46f1-916b-0d2cd4908e43)
 



