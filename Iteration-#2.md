## What has been done in Iteration 2? ![Static Badge](https://img.shields.io/badge/DONE%20BY:-RODRIGO%20PALOMARES-red)
The **Functional Requirement 2** has been mapped to **Use Case 2**, defined at [Iteration #0 FR2](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#data-owners). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of **Elaboration Phase**, it means it is being developed one of the most critical use cases. In this case, we will be adding collaborators to projects, therefore giving them permissions to modify the project.

## Index
1. [Requirements](#requirements)
2. [Analysis](#analysis)
3. [Design](#design)
4. [Implementation](#implementation)
5. [Testing](#testing)

> ⚠️**Note 1:** Initially, we did not create two different `.vpp` files for the client and server applications, which was incorrect since they are separate applications. By the end of the **Elaboration Phase**, these files were divided as we realized about our error.

> ⚠️**Note 2:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separaed `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.

> ⚠️**Note 3:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separaed `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.


## Requirements
![image](https://github.com/user-attachments/assets/aa33e7ec-8d78-4435-a7af-1e7413a19ec3)

This phase includes the development of the following tasks on our `.vpp`: 
* **Textual Analysis** of the Use Case. This will be exactly the same for client and server application:
![image](https://github.com/user-attachments/assets/67bd4ed0-79c6-461c-95af-259083a1d944)
> ⚠️**Note 4:** The same Textual Analysis was conducted for both the client and the server, which was incorrect as the "System Client" actor is specific to the server.
* **Use Case Diagram**
    - Client Application:

      ![image](https://github.com/user-attachments/assets/0f3a492f-5cfd-4338-80a8-8ec5f13c2ea2)

    - Server Application:

      ![image](https://github.com/user-attachments/assets/a43f1400-7a16-477d-a17d-f8ebf33f843b)

* **Basic Workflow**: 
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/082fe9f2-7d7e-4811-8490-7521e24abafb)
      ![image](https://github.com/user-attachments/assets/1e4ef459-f981-4453-9c1c-a21376422cd3)



    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/59aef436-1ccc-43c8-9c65-1f79e69e19bc)
      ![image](https://github.com/user-attachments/assets/a6b6734d-f13e-45f4-8441-0bbff345f5e3)


## Analysis
![image](https://github.com/user-attachments/assets/b9bcb4fc-6d14-4288-a5ed-acc6c219d3f7)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Class Diagram**: 
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/d87ec45e-f7e2-40ea-8791-653a03d9bf46)


    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/a17ad1a5-578e-408d-8c14-52590938d0aa)

* **Dynamic View's** Communication Diagram:  
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/5512fd49-01b9-44f7-952e-538cdf56044e)


    - Server Application:
       
  
      ![image](https://github.com/user-attachments/assets/775bb1ed-299d-4e38-8370-2f738660f83e)

## Design
![image](https://github.com/user-attachments/assets/db5551a0-10bb-47a9-bd8f-48e9e187aeeb)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Design Class Diagram**: 
    - Client Application:
      
      ![image](https://github.com/user-attachments/assets/f8f4e50c-e953-4d29-8846-6971cd068038)

    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/0072619d-d153-4137-9ff0-6fdfc7b265c2)

* **Dynamic View's** Communication Diagram:  
    - Client Application:
    
      ![image](https://github.com/user-attachments/assets/e933d12a-7fad-4b5a-8aec-87d64ff99c5d)

    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/3f1f5dfd-542a-4371-b276-af99411965e1)

## Implementation
![image](https://github.com/user-attachments/assets/cb1f0e21-95a5-4ed4-b670-8ce7026ffd33)

On this phase the diagram's methods and classes will be generated in Eclipse by applying **Forwarding Engineering**: 
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/6c6e8559-34be-47e8-ba22-1cf2a104a4d2)

* Server Application:
    
  ![image](https://github.com/user-attachments/assets/4c9926f6-6b33-4dee-8f6c-d6e7b325953d) 

## Testing
![image](https://github.com/user-attachments/assets/69fe316b-1e9b-4c0d-84ea-02ebf54a91b7)

On this phase the implemented code will be tested making use of unitary tests:
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/069a7d34-652d-4570-aaaa-5b4eac6c655e)

* Server Application:
         
  ![image](https://github.com/user-attachments/assets/f7d465a0-8f72-417c-8c00-95af15e3e2da)
 



