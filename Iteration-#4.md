> ⚠️**Note 1:** Initially, the edits of the wiki pages for iteration 4 and 10 has not been made according to the agenda (but they are correct in the branches), this means that maybe the hours of the commits of the pages are not correct.

> ⚠️**Note 2:** Initially, the contents of the iteration 4 page commits are not right, the commits are not incremental and just show the final edit including all RADIT phases (my mate did change my final page for just adding an extra note in the last commit (Note 3)). The same happens with the edits of iteration 10 which even though they are incremental, the remaining phases of RADIT are a copy of the ones in iteration 4. Now it is correct.

> ⚠️**Note 3:** Initially, the modifications on the vpps of visual paradigm were done including weekends (maybe the last modification of a diagram is Saturday) which does not respect the working hours. Until iteration 13 (iteration 4 and 10 are the ones in this trouble) this error is not fixed.

## What has been done in Iteration 4? ![Static Badge](https://img.shields.io/badge/DONE%20BY:-ANTONIO%20HUERTOS-blue)
The **Functional Requirement 8** has been mapped to **Use Case 8**, defined at [Iteration #0 FR8](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#data-stakeholders). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of **Elaboration Phase**, the use case developed is very critical. In this case, data proposed by the data stakeholders will be inserted into the Data Base.

## Index
1. [Requirements](#requirements)
2. [Analysis](#analysis)
3. [Design](#design)
4. [Implementation](#implementation)
5. [Testing](#testing)

> ⚠️**Note 4:** Initially, we did not create two different `.vpp` files for the client and server applications, which was incorrect since they are separate applications. By the end of the **Elaboration Phase**, these files were divided as we realized about our error.

> ⚠️**Note 5:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separaed `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.

> ⚠️**Note 6:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separaed `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.

## Requirements
![image](https://github.com/user-attachments/assets/16afb310-170f-4811-8d5f-149ec9b0c05c)

This phase includes the development of the following tasks on our `.vpp`: 
* **Textual Analysis** of the Use Case. This will be exactly the same for client and server application:
![image](https://github.com/user-attachments/assets/cbed5620-780a-4708-9d7c-3ebe35d67567)
> ⚠️**Note 7:** The same Textual Analysis was conducted for both the client and the server, which was incorrect as the "System Client" actor is specific to the server.
* **Use Case Diagram**
    - Client Application:
      
      ![image](https://github.com/user-attachments/assets/0513be55-b6ea-426d-9db4-876b9b5604ef)

    - Server Application:
      
      ![image](https://github.com/user-attachments/assets/6cf8ce11-aae9-44df-9d95-44466ffa45f0)

* **Basic Workflow**: 
    - Client Application:

            
      ![image](https://github.com/user-attachments/assets/726d60e2-67ad-4bcc-afac-9f633ac481cf)

      ![image](https://github.com/user-attachments/assets/759607e5-6b96-47d2-bfd6-3ec7e0589139)


    - Server Application:
         
      
      ![image](https://github.com/user-attachments/assets/c96c1ff2-d2e8-440a-b58e-b777aa1f8ab8)

      ![image](https://github.com/user-attachments/assets/4dbb6077-028f-4f9b-b5d4-1c074f701eee)


## Analysis
![image](https://github.com/user-attachments/assets/5efede20-c338-4beb-8989-10757ac259e7)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Class Diagram**: 
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/7bf23262-433f-426a-8593-a567cc9a5b8f)


    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/faa1b705-43a7-4149-b4c8-5ef01a561872)

* **Dynamic View's** Communication Diagram:  
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/c6919afa-226d-4067-9985-2f2ce0c9285e)


    - Server Application:
       
  
      ![image](https://github.com/user-attachments/assets/12eebf91-c0f1-4bb2-a333-9c35d563a657) 


## Design
![image](https://github.com/user-attachments/assets/85c00d71-37a4-4d48-9db1-6a7a67418f8d)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Design Class Diagram**: 
    - Client Application:
      
      ![image](https://github.com/user-attachments/assets/19dc96f7-71f1-416a-9685-d2fe0d31981b)

    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/f9f876ce-b3d0-4eef-aaed-3e920bf8e293)

* **Dynamic View's** Communication Diagram:  
    - Client Application:
    
      ![image](https://github.com/user-attachments/assets/b697870b-fb47-4a2a-bc0c-5dc4b3dcb367)

    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/aad34df4-d250-40ae-973a-759cefaeb8b1) 

## Implementation
![image](https://github.com/user-attachments/assets/368b798d-ee03-4126-9930-873bdaecb41d)

On this phase the diagram's methods and classes will be generated in Eclipse by applying **Forwarding Engineering**: 
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/f426aa2b-b8c9-4e72-8d53-b7cc3b4ccdeb)
  
  ![image](https://github.com/user-attachments/assets/745fbd2a-fd20-44bd-bc18-8424006ab001)

  ![image](https://github.com/user-attachments/assets/45d5a951-4127-414c-b5d1-92db4d3bc037)

* Server Application:
      
  ![image](https://github.com/user-attachments/assets/962c4b78-5565-4428-9f9c-6b5b07318a6d)

  ![image](https://github.com/user-attachments/assets/7d047ee4-afdd-45a7-9bf3-7907e9d7b85e)

  ![image](https://github.com/user-attachments/assets/9384febc-ad1c-49fe-926f-1ff9fb9b7723)

## Testing
![image](https://github.com/user-attachments/assets/fe5fda83-9e10-4fa2-90eb-92b3b15af4b8)

On this phase the implemented code will be tested making use of unitary tests:
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/59899db3-da75-417a-9c38-3b2fde4f0069)

  ![image](https://github.com/user-attachments/assets/d9863a61-f0ab-41ab-92bb-6d9cbb08e949)

  ![image](https://github.com/user-attachments/assets/fe71fe58-bf0e-4a1c-89e8-c52c0ef5f52e)

* Server Application:
         
  ![image](https://github.com/user-attachments/assets/16eccdad-ef48-418b-94c0-406629a6b9d7)
 
  ![image](https://github.com/user-attachments/assets/a520105d-8208-4aca-9fd2-66644ad62993)

  ![image](https://github.com/user-attachments/assets/9d86b2c7-51d1-45cc-b07f-1295e470fbb8)


