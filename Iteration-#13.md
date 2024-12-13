## What has been done in Iteration 13? ![Static Badge](https://img.shields.io/badge/DONE%20BY:-ANTONIO%20HUERTOS-blue)
The **Functional Requirement 10** has been mapped to **Use Case 10**, defined at [Iteration #0 FR10](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#data-stakeholders). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of **Construction Phase**, the use case developed is less critical than the ones of the **Elaboration Phase**. In this case, data stakeholders will be provided with a data quality report about the corresponding data asset map.

## Index
1. [Requirements](#requirements)
2. [Analysis](#analysis)
3. [Design](#design)
4. [Implementation](#implementation)
5. [Testing](#testing)

> ⚠️**Note 1:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separated `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.

> ⚠️**Note 2:** Initially, the modifications on the vpps of visual paradigm were done including weekends (maybe the last modification of a diagram is Saturday) which does not respect the working hours. Until iteration 13 (iteration 4 and 10 are the ones in this trouble) this error is not fixed. The error in iteration 13 is fixed from Design onwards.

> ⚠️**Note 3:** Until now, the priority specified for this iteration was "medium" and should be "low", so in the project management window of the component itself and its diagrams, the priority should be low. It is changed in the global vpp.

> ⚠️**Note 4:** For component 13, for iteration and testing phases, the "pom" file showed is not the correct one because the original one already generated as template was not modified as the correct pom files were used locally.

> ⚠️**Note 5:** The image for seeing testing hours was wrong. Now it is right.

## Requirements
![image](https://github.com/user-attachments/assets/cc878268-bbc6-45ef-b84f-2c0a3e2199e3)

This phase includes the development of the following tasks on our `.vpp`:

* **Textual Analysis** of the Use Case.
  - Client Application:

      ![image](https://github.com/user-attachments/assets/64e998aa-0601-4743-8641-79d6daa1aa76)

  - Server Application:

      ![image](https://github.com/user-attachments/assets/d74cc4b3-02b6-4db0-b677-7251679018ce)

* **Use Case Diagram**
    - Client Application:
      
      ![image](https://github.com/user-attachments/assets/e4cab775-1527-430d-bf90-6c54e8fba010)

    - Server Application:
      
      ![image](https://github.com/user-attachments/assets/4ee1fbbe-c6c1-4415-ad9b-d21dc375e73e)

* **Basic Workflow**: 
    - Client Application:

            
      ![image](https://github.com/user-attachments/assets/3c4a1bde-fb36-428d-9557-2b77b6920e55)


    - Server Application:
         
            
      ![image](https://github.com/user-attachments/assets/61213bf6-3ae5-4231-8119-250174943821)

## Analysis
![image](https://github.com/user-attachments/assets/280a1db0-3590-49a3-9e80-ecab2fb64322)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Class Diagram**: 
    - Client Application:

      ![image](https://github.com/user-attachments/assets/948f0736-d3aa-4441-a75c-cdb85b72fa0d)

    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/9ef46500-552c-46d5-91f9-4dda2a224234)

* **Dynamic View's** Communication Diagram:  
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/864599f1-a709-4d8c-a788-b9b6596a8c6a)


    - Server Application:
       
  
      ![image](https://github.com/user-attachments/assets/4d0fc177-6ac5-41c6-ab4d-47bae88af754)

## Design
![image](https://github.com/user-attachments/assets/30b73468-bf7c-4e77-9455-671e6118e452)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Design Class Diagram**: 
    - Client Application:
      
      ![image](https://github.com/user-attachments/assets/577c3cb9-3679-4547-83be-028bce64edac)

    - Server Application:

      ![image](https://github.com/user-attachments/assets/25befffa-9c8b-4370-a7f0-4734e8760fc1)

* **Dynamic View's** Sequence Diagram:  
    - Client Application:
    
      ![image](https://github.com/user-attachments/assets/9d6c0da0-6437-4316-8069-8817d366ec4a)

    - Server Application:

      ![image](https://github.com/user-attachments/assets/7faef2d2-557d-41f4-ab9c-40f7a370a09d)

## Implementation
![image](https://github.com/user-attachments/assets/ddf1c4ec-966c-43ad-b929-6e5006775778)

On this phase the diagram's methods and classes will be generated in Eclipse by applying **Forwarding Engineering**: 
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/f61b0a8e-6747-4d6f-9394-15241278fd28)

* Server Application:

  ![image](https://github.com/user-attachments/assets/01b3de17-1b54-4802-863f-aa2ee4a29c08)

## Testing
![image](https://github.com/user-attachments/assets/f9a53f33-cd1d-4318-b1cf-d6c288627185)

On this phase the implemented code will be tested making use of unitary tests:
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/5f730b64-9c76-48e2-890e-a4f9305af2e7)

* Server Application:
         
  ![image](https://github.com/user-attachments/assets/bca8442c-d695-4407-8f3f-dcccf9f9540c)