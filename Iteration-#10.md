> ⚠️**Note 1:** Initially, the edits of the wiki pages for iteration 4 and 10 has not been made according to the agenda (but they are correct in the branches), this means that maybe the hours of the commits of the pages are not correct. Nevertheless for the last commit which is the one prior to this one, the commit was made at the correct time but its name is wrong 'iteration 11'. Now it is correct for this commit.

> ⚠️**Note 2:** Initially, the contents of the iteration 4 page commits are not right, the commits are not incremental and just show the final edit including all RADIT phases (my mate did change my final page for just adding an extra note in the last commit (Note 3)). The same happens with the edits of iteration 10 which even though they are incremental, the remaining phases of RADIT are a copy of the ones in iteration 4. Now it is correct.

> ⚠️**Note 3:** Initially, the modifications on the vpps of visual paradigm were done including weekends (maybe the last modification of a diagram is Saturday) which does not respect the working hours. Until iteration 13 (iteration 4 and 10 are the ones in this trouble) this error is not fixed.

## What has been done in Iteration 10? ![Static Badge](https://img.shields.io/badge/DONE%20BY:-ANTONIO%20HUERTOS-blue)
The **Functional Requirement 12** has been mapped to **Use Case 12**, defined at [Iteration #0 FR12](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#data-quality-managers). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of **Construction Phase**, the use case developed is less critical than the ones of the **Elaboration Phase**. In this case, data quality managers will be provided with calculated measures about the data asset map.

## Index
1. [Requirements](#requirements)
2. [Analysis](#analysis)
3. [Design](#design)
4. [Implementation](#implementation)
5. [Testing](#testing)

> ⚠️**Note 4:** Due to limited resources, it was impossible to generate all components in a single `.vpp`. In other words, each team member has been doing its own commits on separated `.vpp` files. As a workaround, at the end of each cycle's phase, we manually copy the generated diagrams.

## Requirements
![image](https://github.com/user-attachments/assets/496e870b-da6e-4703-a51b-1f88f3d2916a)

This phase includes the development of the following tasks on our `.vpp`:

* **Textual Analysis** of the Use Case.
  - Client Application:

      ![image](https://github.com/user-attachments/assets/25b0a50c-026e-418d-9a76-32a07c454e12)

  - Server Application:

      ![image](https://github.com/user-attachments/assets/1d46d26e-2f16-457b-8e13-fb8e74b82ba1)

* **Use Case Diagram**
    - Client Application:
      
      ![image](https://github.com/user-attachments/assets/e782f3b7-c479-4d33-bf28-1ddc3c690061)

    - Server Application:
      
      ![image](https://github.com/user-attachments/assets/24b8caae-4724-4afd-aec2-7818b5ffa0e2)

* **Basic Workflow**: 
    - Client Application:

            
      ![image](https://github.com/user-attachments/assets/bd6c157f-46ec-483e-9b89-c1115aa25b7b)


    - Server Application:
         
            
      ![image](https://github.com/user-attachments/assets/d88dc09e-e7de-4911-8aac-f64817d21fbd)


## Analysis
![image](https://github.com/user-attachments/assets/b203b9fa-3a63-4660-a852-bdbee3ef4561)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Class Diagram**: 
    - Client Application:

      ![image](https://github.com/user-attachments/assets/3f4fac63-d13e-4863-928a-5cfc8eed3aab)

    - Server Application:
         
      ![image](https://github.com/user-attachments/assets/b01dd054-ed9f-4301-a6f7-e5c761f3904c)

* **Dynamic View's** Communication Diagram:  
    - Client Application:

      
      ![image](https://github.com/user-attachments/assets/ab70e2b4-fb40-4971-a9d3-3f2fa9ad00c5)


    - Server Application:
       
  
      ![image](https://github.com/user-attachments/assets/e5db8bb9-0cae-456c-bcd9-51e9f6fe691c)

> ⚠️**Note 5:** An error has been corrected, in Design "Server Application" did not appear for its dynamic view.
## Design
![image](https://github.com/user-attachments/assets/19050b46-fd1c-4bbe-b524-b1fec7b79fd3)

This phase includes the development of the following tasks on our `.vpp`:
* **Static View's Design Class Diagram**: 
    - Client Application:
      
      ![image](https://github.com/user-attachments/assets/b375458a-7721-458a-bc4d-ad1855e8e3b2)

    - Server Application:

      ![image](https://github.com/user-attachments/assets/b50733c8-f871-4c44-917b-36bd21f490c8)

* **Dynamic View's** Sequence Diagram:  
    - Client Application:
    
      ![image](https://github.com/user-attachments/assets/52f4ee7e-0dc3-4bde-ad11-fc1de5823186)

    - Server Application:

      ![image](https://github.com/user-attachments/assets/ca95ab76-8ab9-4a83-8731-45693cae56ae)

## Implementation
![image](https://github.com/user-attachments/assets/17db4cc9-41e4-40f5-b623-badd50aa47d5)

On this phase the diagram's methods and classes will be generated in Eclipse by applying **Forwarding Engineering**: 
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/d198f4b9-3c00-4517-ba1e-631ad8a1cd00)

* Server Application:

  ![image](https://github.com/user-attachments/assets/4f612be0-9aa9-4570-a156-4698476bc837)

## Testing
![image](https://github.com/user-attachments/assets/0e7261d9-5c1d-409f-9e0b-37db4757495e)

On this phase the implemented code will be tested making use of unitary tests:
* Client Application:
    
  ![image](https://github.com/user-attachments/assets/7d96635b-5544-43be-9ed0-0ae0cd84399d)

* Server Application:
         
  ![image](https://github.com/user-attachments/assets/6831489c-b9de-4a1a-a098-c11eac943962)




