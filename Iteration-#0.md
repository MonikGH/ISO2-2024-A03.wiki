# Functional Requirements:
## Data owners:
* **FR1**: Configure projects to create a data asset map for one or more business processes.
* **FR2**: Select and incorporate data stakeholders as specific project collaborators, enabling them to execute each project, describing the security aspects they must have to access the data.
* **FR3**: Identify the data included in the project, classifying and categorizing them appropriately or approving proposals made by other stakeholders.
* **FR4**: Select data sources from where to identify data.
* **FR5**: Approve or reject the results of the corresponding workflows.
* **FR6**: Assign tasks to stakeholders through a ticketing system.
* **FR7**: Finalize projects.

## Data stakeholders:
* **FR8**: Propose data to the data map.
* **FR9**: Propose metadata for identified data, being able to use data discovery functionalities in data repositories.
* **FR10**: Request data quality reports.

## Security managers:
* **FR11**: Manage access permissions for different types of users (stakeholders, managers, etc.) to access resources managed by the tool.

## Data quality managers:
* **FR12**: Perform data quality measurements on data asset maps.
* **FR13**: Perform data quality evaluations on data asset maps.
* **FR14**: Prepare data quality reports on data asset maps for those who request it.

## Metadata users:
* **FR15**: Access metadata and different types of assets, considering the security restrictions they may have.

# Mapping functional requirements into use cases (1:1)
Once all functinal requirements have been identified, we map them in use cases following that one functional requirement will be mapped to one use case (1:1). Since it is required to develop two systems: client and server, for each use case in the client application it will exist also in the server application.
In addition, we will assign three different levels of priority to this use cases, taking into account that Visual Paradigm only allow us to select between high(1), medium(2) or low (3) priority.

### Effort estimation for the Server application of the MDX C/S

| Req.  | UC   | Priority (CRUD)  | Reqs | Analysis | Design | Implementation | Testing |
|-------|------|------------------|------|----------|--------|----------------|---------|
| FR1   | UC1  | 1 (Create)       | 3    | 3        | 10     | 15             | 3       |
| FR2   | UC2  | 1 (Create)       | 2    | 2        | 8      | 12             | 2       |
| FR3   | UC3  | 2 (Read)         | 2    | 2        | 5      | 8              | 1       |
| FR4   | UC4  | 2 (Read)         | 1    | 1        | 4      | 5              | 1       |
| FR5   | UC5  | 1 (Approve)      | 3    | 3        | 10     | 15             | 3       |
| FR6   | UC6  | 2 (Create/Update)| 2    | 2        | 6      | 10             | 2       |
| FR7   | UC7  | 3 (Finalize)     | 2    | 1        | 5      | 8              | 1       |
| FR8   | UC8  | 1 (Create)       | 1    | 1        | 4      | 5              | 1       |
| FR9   | UC9  | 2 (Propose)      | 1    | 2        | 4      | 5              | 1       |
| FR10  | UC10 | 2 (Request)      | 1    | 2        | 4      | 5              | 1       |
| FR11  | UC11 | 1 (Manage)       | 1    | 3        | 8      | 12             | 2       |
| FR12  | UC12 | 2 (Measure)      | 2    | 2        | 8      | 10             | 2       |
| FR13  | UC13 | 2 (Evaluate)     | 2    | 2        | 8      | 10             | 2       |
| FR14  | UC14 | 2 (Report)       | 2    | 2        | 8      | 10             | 2       |
| FR15  | UC15 | 3 (Access)       | 1    | 2        | 5      | 8              | 1       |


### Effort estimation for the Client application of the MDX C/S

| Req#  | UC   | Priority (CRUD)  | Reqs | Analysis | Design | Implementation | Testing |
|-------|------|------------------|------|----------|--------|----------------|---------|
| FR1   | UC1  | 1 (Create)       | 2    | 2        | 8      | 12             | 3       |
| FR2   | UC2  | 1 (Create)       | 4    | 2        | 8      | 10             | 3       |
| FR3   | UC3  | 2 (Read)         | 2    | 2        | 4      | 6              | 1       |
| FR4   | UC4  | 2 (Read)         | 1    | 1        | 4      | 5              | 1       |
| FR5   | UC5  | 1 (Approve)      | 2    | 2        | 8      | 12             | 3       |
| FR6   | UC6  | 2 (Create/Update)| 4    | 2        | 8      | 10             | 3       |
| FR7   | UC7  | 3 (Finalize)     | 2    | 1        | 4      | 6              | 1       |
| FR8   | UC8  | 1 (Create)       | 1    | 1        | 4      | 5              | 1       |
| FR9   | UC9  | 2 (Propose)      | 1    | 2        | 4      | 5              | 1       |
| FR10  | UC10 | 2 (Request)      | 1    | 2        | 4      | 5              | 1       |
| FR11  | UC11 | 1 (Manage)       | 1    | 3        | 8      | 10             | 2       |
| FR12  | UC12 | 2 (Measure)      | 2    | 2        | 6      | 8              | 2       |
| FR13  | UC13 | 2 (Evaluate)     | 2    | 2        | 6      | 8              | 2       |
| FR14  | UC14 | 2 (Report)       | 2    | 2        | 6      | 8              | 2       |
| FR15  | UC15 | 3 (Access)       | 1    | 1        | 5      | 6              | 1       |

