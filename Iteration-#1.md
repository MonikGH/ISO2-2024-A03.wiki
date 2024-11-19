## What has been done in Iteration 1? ![Static Badge](https://img.shields.io/badge/DONE%20BY:-DANIEL%20SÁNCHEZ%20CASTRO-green)

The **Functional Requirement 1** has been mapped to **Use Case 1**, defined at [Iteration #0 FR1](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#data-owners). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of **Elaboration Phase**, it means it is being developed one of the most critical use cases. In this case, we will be writing into the DataBase.

## Index
1. [Requirements](#requirements)
2. [Analysis](#analysis)
3. [Design](#design)
4. [Implementation](#implementation)
5. [Testing](#testing)

> ⚠️**Note 1:** Initially, we did not create two different `.vpp` files for the client and server applications, which was incorrect since they are separate applications. By the end of the **Elaboration Phase**, these files were divided as we realized about our error.

> ⚠️**Note 2:** On the screenshots found on each iteration from **Elaboration Phase**, it can be seen different names for each system on client side. This is wrong, as they must be the same as they all belong to a single system.
  
> ⚠️**Note 3:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separaed `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.

## Requirements
![Hours on Requirements](https://github.com/user-attachments/assets/784aaaab-41b7-4bb5-acf4-b0e2135ac194)

This phase includes the development of the following tasks on our `.vpp`: 
* **Textual Analysis** of the Use Case. This will be exactly the same for client and server application:
![Textual Analysis](https://github.com/user-attachments/assets/3e62ae0e-a75d-4960-9cb9-acc13f4857d4)
> ⚠**Note 4:** The same Textual Analysis was conducted for both the client and the server, which was incorrect as the "System Client" actor is specific to the server.
* **Use Case Diagram**
    - Client Application:

      ![Use Case Diagram DO](https://github.com/user-attachments/assets/e0822107-8c97-4512-8140-a3afab8bc812)

    - Server Application:

      ![Use Case Diagram Server](https://github.com/user-attachments/assets/7a1cadf6-f457-4181-baee-d886301cf1c2)
      
* **Basic Workflow**: 
    - Client Application:
      
      ![Client Flow of Events](https://github.com/user-attachments/assets/c7fa6955-440b-439a-9465-ff04490dd0de)

    - Server Application:
         
      ![Server Flow of Events](https://github.com/user-attachments/assets/66f1f272-6b13-4a3f-aa7d-76f1094ddbe1)

## Analysis
![Hours on Analysis](https://github.com/user-attachments/assets/f9c56ae7-76cc-4092-a1cd-1334bd4b61e0)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Class Diagram**: 
    - Client Application:

      ![AnalysisStaticComponent1_Client](https://github.com/user-attachments/assets/dd188af4-49a5-4ef0-accf-5a671ad77e61)

    - Server Application:
         
      ![AnalysisStaticComponent1_Server](https://github.com/user-attachments/assets/e9bed76e-871a-436b-bc71-585fdf7398e3)


* **Dynamic View's** Communication Diagram:  
    - Client Application:
      
      ![AnalysisDynamicComponent1_Client](https://github.com/user-attachments/assets/913b985f-31c5-4fc8-9258-07dd8a96234d)

    - Server Application:
       
      ![AnalysisDynamicComponent1_Server](https://github.com/user-attachments/assets/3c488e31-cb01-4caa-b014-62be8da47bf4)


## Design
![Hours on Design](https://github.com/user-attachments/assets/94b2ca40-f198-4e11-9d5c-2529042b515e)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Design Class Diagram**: 
    - Client Application:

     ![DesignStaticComponent1_Client](https://github.com/user-attachments/assets/cfde483f-6923-4a23-944e-faae3781bb94)

    - Server Application:
         
     ![DesignStaticComponent1_Server](https://github.com/user-attachments/assets/41c834ed-101f-419e-9f7c-cbe38971650d)

* **Dynamic View's** Communication Diagram:  
    - Client Application:
    
      ![DynamicDesignComponent1_Client](https://github.com/user-attachments/assets/91be0f2e-1765-44dc-a3f0-e9d4063dc1f5)

    - Server Application:
         
      ![DynamicDesignComponent1_Server](https://github.com/user-attachments/assets/b13bc679-56c2-467f-a871-aa1b602322de)

## Implementation
![Hours on Implementation](https://github.com/user-attachments/assets/fbaafd21-d854-4c49-b923-ac1ca423ba28)

On this phase the diagram's methods and classes will be generated in Eclipse by applying **Forwarding Engineering**: 
* Client Application:
    
![Client Implementation](https://github.com/user-attachments/assets/a6f0314e-3c08-47e6-8a22-e574db6564ce)

* Server Application:

![Server Implementation](https://github.com/user-attachments/assets/eb81f8e1-f5aa-4927-9100-c0ed9ef7d5cc)

## Testing
![Hours on Testing](https://github.com/user-attachments/assets/cb274933-4ca1-46ef-a206-fd27938f0208)

On this phase the implemented code will be tested making use of unitary tests:
* Client Application:
    
![Client Testing](https://github.com/user-attachments/assets/6f947430-6c24-4b37-8e9f-06684ecbb357)

* Server Application:
         
![Server Testing](https://github.com/user-attachments/assets/c724ccdd-5bde-4a99-973f-183a5c544e7f)
 

