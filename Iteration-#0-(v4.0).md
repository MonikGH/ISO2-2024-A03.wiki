# Introduction to Iteration 0

The goal of this iteration is to establish our project agenda, estimate the project duration, set the completion date, and calculate the project cost. To achieve these objectives, the following steps will be followed:

- **Identify the functional requirements.**
- **Map the functional requirements to use cases.**
- **Select the priority of the different use cases.**
- **Plan iteration sequences** ensuring high-priority items are completed first.
- **Estimate the cost, duration, and end date of the project.**

# Functional Requirements:
## Data owners:
* **FR1**: Configure projects to create a data asset map for one or more business processes.
* **FR2**: Select and incorporate data stakeholders as specific project collaborators, enabling them to execute each project, describing the security aspects they must have to access the data.
* **FR3**: Identify the data included in the project, classifying and categorizing them appropriately or approving proposals made by other stakeholders.
* **FR4**: Select data sources from where to identify data.
* **FR5**: Approve or reject the results of the corresponding workflows.
* **FR6**: Assign tasks to stakeholders through a ticketing system.
* **FR7**: Finalize projects.

![Data Owner](https://github.com/user-attachments/assets/0b330428-1a72-4e3d-873b-977e89040726)

## Data stakeholders:
* **FR8**: Propose data to the data map.
* **FR9**: Propose metadata for identified data, being able to use data discovery functionalities in data repositories.
* **FR10**: Request data quality reports.

![Data Stakeholder](https://github.com/user-attachments/assets/ddeda3fc-f7b2-4817-b90c-5dad1ea2da58)

## Security managers:
* **FR11**: Manage access permissions for different types of users (stakeholders, managers, etc.) to access resources managed by the tool.

![Security Manager](https://github.com/user-attachments/assets/e65c093d-fbcd-4579-ab9a-6e629539ed98)

## Data quality managers:
* **FR12**: Perform data quality measurements on data asset maps.
* **FR13**: Perform data quality evaluations on data asset maps.
* **FR14**: Prepare data quality reports on data asset maps for those who request it.

![Data Quality Manager](https://github.com/user-attachments/assets/b9ebd239-b174-420e-a0b9-340d65fe8ba8)


## Metadata users:
* **FR15**: Access metadata and different types of assets, considering the security restrictions they may have.

![Metadata User](https://github.com/user-attachments/assets/00322548-89a6-4ae0-ac00-f8836eed7ba0)

## Server:
Has no functional requirements, but is also an actor of our system.

![Server](https://github.com/user-attachments/assets/056fa282-640b-4fb9-8444-65112481bcc5)

# Mapping functional requirements into use cases (1:1)
Once all functinal requirements have been identified, we map them in use cases following that one functional requirement will be mapped to one use case (1:1). Since it is required to develop two systems: client and server, for each use case in the client application it will exist also in the server application.
In addition, we will assign three different levels of priority to this use cases, taking into account that Visual Paradigm only allow us to select between high(1), medium(2) or low (3) priority.
To assign Priority levels, CRUD system was used when possible: giving more importance to Create operations than Reading ones, for example (it is not possible to read something that does not exist).

### Effort estimation for the Server application of the MDX C/S

| #Req  | UC   | Priority | Reqs | Analysis | Design | Implementation | Testing |
|-------|------|----------|------|----------|--------|----------------|---------|
| FR1   | UC1  | 1        | 7    | 5        | 10     | 13             | 5       |
| FR2   | UC2  | 1        | 8    | 5        | 10     | 12             | 5       |
| FR3   | UC3  | 2        | 8    | 5        | 10     | 12             | 5       |
| FR4   | UC4  | 2        | 6    | 5        | 10     | 12             | 5       |
| FR5   | UC5  | 1        | 7    | 4        | 10     | 15             | 3       |
| FR6   | UC6  | 2        | 7    | 4        | 10     | 10             | 5       |
| FR7   | UC7  | 3        | 7    | 4        | 10     | 10             | 5       |
| FR8   | UC8  | 1        | 8    | 6        | 10     | 15             | 5       |
| FR9   | UC9  | 2        | 8    | 5        | 10     | 12             | 5       |
| FR10  | UC10 | 3        | 8    | 5        | 10     | 12             | 5       |
| FR11  | UC11 | 1        | 6    | 5        | 10     | 12             | 5       |
| FR12  | UC12 | 2        | 6    | 5        | 10     | 12             | 5       |
| FR13  | UC13 | 2        | 7    | 4        | 10     | 10             | 5       |
| FR14  | UC14 | 2        | 6    | 5        | 10     | 12             | 5       |
| FR15  | UC15 | 3        | 8    | 5        | 10     | 12             | 5       |


### Effort estimation for the Client application of the MDX C/S

| #Req  | UC   | Priority | Reqs | Analysis | Design | Implementation | Testing |
|-------|------|----------|------|----------|--------|----------------|---------|
| FR1   | UC1  | 1        | 7    | 5        | 12     | 10             | 5       |
| FR2   | UC2  | 1        | 6    | 6        | 10     | 12             | 5       |
| FR3   | UC3  | 2        | 6    | 5        | 10     | 12             | 6       |
| FR4   | UC4  | 2        | 7    | 4        | 10     | 10             | 5       |
| FR5   | UC5  | 1        | 6    | 5        | 10     | 12             | 6       |
| FR6   | UC6  | 2        | 8    | 5        | 10     | 12             | 5       |
| FR7   | UC7  | 3        | 8    | 5        | 10     | 12             | 5       |
| FR8   | UC8  | 1        | 7    | 4        | 10     | 10             | 5       |
| FR9   | UC9  | 2        | 8    | 5        | 10     | 6              | 8       |
| FR10  | UC10 | 3        | 7    | 4        | 10     | 10             | 5       |
| FR11  | UC11 | 1        | 8    | 4        | 10     | 15             | 5       |
| FR12  | UC12 | 2        | 6    | 7        | 12     | 8              | 6       |
| FR13  | UC13 | 2        | 6    | 5        | 10     | 12             | 6       |
| FR14  | UC14 | 2        | 6    | 5        | 10     | 12             | 6       |
| FR15  | UC15 | 3        | 6    | 5        | 10     | 12             | 5       |

Those tables can be seen on Excel:
![image](https://github.com/user-attachments/assets/cbefadcb-4578-4483-9fa0-c46d2eebb044)

# Creating agenda
For this part, an Excel file was created with all 4 stages of UDP.
* The first part, **Inception**, was named as it0, which is done in this Wiki Page.
* After the **Elaboration** part, the objective is having the System Architecture. In our problem, this is having all Functional Requirements with Priority 1. This will last 5 iterations (it1 - it5).
* Then, in **Construction** phase, all the rest of functional requirements can be found. This will be the longest phase including 10 iterations (it6 - it15).
* Finally, in the **Transition** part, final version and deployment can be found.


![Agenda](https://github.com/user-attachments/assets/6d2ca0e2-f835-4a7c-841f-00f6301b0428)


Taking into account the different cost per hour of each type of employee, Excel calculates the price of each iteration. It is also detailed how much hours are dedicated for each RADIT phase.

![Hours per phase](https://github.com/user-attachments/assets/3b8a36f8-fbee-4ce9-96f7-c03b1066d6ac)


Taking into account a week has 40 workable hours, number of weeks can also be computed (for 1 worker).

As a summary:
* Total Hours: 1161 h
* Total Budget: 48.820,00 €

![image](https://github.com/user-attachments/assets/124b5dfd-ee7d-436e-8cf0-be98c3d08f17)

As a curiosity, total money earned by each person can also be consulted. (x is a new member who we do not know yet).

![image](https://github.com/user-attachments/assets/507dc932-5da0-41f7-8f38-87822feeca50)


The whole Excel file can be checked on [this file](https://pruebasaluuclm-my.sharepoint.com/:x:/g/personal/daniel_sanchez55_alu_uclm_es/EQBhj49NGslIsUfEE_qEiO0Br4yLIKAcoo7vbINCZnCevw?e=5yaZ2P).

# Versioning
During this iteration, versioning was also agreed:
* MAJOR starting from 0 for releases: There will be 3 versions (Alpha, Beta and Final Release).
* minor starting from 0 for components: There will be as versions as components per phase.
* patch: For minor changes on code.