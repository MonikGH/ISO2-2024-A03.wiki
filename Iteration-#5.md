## What has been done in Iteration 5? ![Static Badge](https://img.shields.io/badge/DONE%20BY:-CARLOS%20NARANJO-orange)
The **Functional Requirement 11** has been mapped to **Use Case 11**, defined at [Iteration #0 FR11](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#security-managers). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of **Elaboration Phase**, it means it is being developed one of the most critical use cases. In this case, we are managing the permissions the different users have in the system.

## Index
- [What has been done in Iteration 5? ](#what-has-been-done-in-iteration-5-)
- [Index](#index)
- [Requirements](#requirements)
- [Analysis](#analysis)
- [Design](#design)
- [Implementation](#implementation)
- [Testing](#testing)

> ⚠️**Note 1:** Initially, we did not create two different `.vpp` files for the client and server applications, which was incorrect since they are separate applications. By the end of the **Elaboration Phase**, these files were divided as we realized about our error.

> ⚠️**Note 2:** On the screenshots found on each iteration from **Elaboration Phase**, it can be seen different names for each system on client side. This is wrong, as they must be the same as they all belong to a single system.

> ⚠️**Note 3:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separaed `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.


## Requirements
![image](https://github.com/user-attachments/assets/5cbbaaee-016d-4624-b998-9bcb49c59bb8)

This phase includes the development of the following tasks on our `.vpp`: 
* **Textual Analysis** of the Use Case. This will be exactly the same for client and server application:
![image](https://github.com/user-attachments/assets/4675e1e4-9975-4276-b248-5d86ee1141b0)
> ⚠️**Note 4:** The same Textual Analysis was conducted for both the client and the server, which was incorrect as the "System Client" actor is specific to the server.
* **Use Case Diagram**
    - Client Application:
      
      ![UCDComponent5_client](https://github.com/user-attachments/assets/8fac983a-37dc-4715-b08a-5fa3eea6c412)


    - Server Application:

      ![UCDComponent5_server](https://github.com/user-attachments/assets/f910b6ad-c602-41ba-a503-5ddfacae4d43)

* **Basic Workflow**: 
    - Client Application:

      
      ![flow_client](https://github.com/user-attachments/assets/4b608f28-abab-4338-bcd4-d3729db22a72)


    - Server Application:
         
      ![flow_server](https://github.com/user-attachments/assets/7d978c79-9e67-447d-b6e2-907944ad0539)

## Analysis
![image](https://github.com/user-attachments/assets/420732c6-714a-476d-ac2b-95d12855da26)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Class Diagram**: 
    - Client Application:

      
      ![ACDComponent5_client](https://github.com/user-attachments/assets/9b31ae17-7157-49d2-861c-16c0338eedad)


    - Server Application:
         
      ![ACDComponent5_server](https://github.com/user-attachments/assets/421b7815-6b56-479b-b0ea-30c157cde47a) 

* **Dynamic View's** Communication Diagram:  
    - Client Application:

      
      ![CDComponent5_client](https://github.com/user-attachments/assets/a6dceaf9-2e79-424f-a436-6cb9e940f6da)


    - Server Application:
       
  
      ![CDComponent5_server](https://github.com/user-attachments/assets/74a2dade-6ef8-4fa5-b019-be67ccea337c) 

## Design
![image](https://github.com/user-attachments/assets/ba241913-59ba-4243-889b-b0e498f2ddf0)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Design Class Diagram**: 
    - Client Application:
      
      ![DCDComponent5_client](https://github.com/user-attachments/assets/6a9c8646-004a-412f-b275-4ddb2e1d2217)

    - Server Application:
         
      ![DCDComponent5_server](https://github.com/user-attachments/assets/27d8323a-509a-45b3-95b8-c76758e9f9fa) 

* **Dynamic View's** Communication Diagram:  
    - Client Application:
    
      ![SDComponent5_client](https://github.com/user-attachments/assets/4f81e1f3-afad-4697-9de9-8be9bda4b83d)

    - Server Application:
         
      ![SDComponent5_server](https://github.com/user-attachments/assets/818236fc-3181-4f56-8598-d81011563fdd)  

## Implementation
![image](https://github.com/user-attachments/assets/9ef3cf24-73ff-4a18-88b5-2fba45593f6e)

On this phase the diagram's methods and classes will be generated in Eclipse by applying **Forwarding Engineering**: 
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/9ab1006c-26c2-4432-84c0-c41412ea67d8)

* Server Application:
    
  ![image](https://github.com/user-attachments/assets/b070af70-1033-4eda-8bab-81206bcf61b3) 

## Testing
![image](https://github.com/user-attachments/assets/282c5007-6769-46ff-b087-aeb436ee1059)

On this phase the implemented code will be tested making use of unitary tests:
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/77f979bf-e421-4b99-b87e-992c0bd88729)

* Server Application:
         
  ![image](https://github.com/user-attachments/assets/c2fb146a-8195-437d-82ca-b554fb70cc46)
 

