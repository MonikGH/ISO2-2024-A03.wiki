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
´
## Data quality managers:
* **FR12**: Perform data quality measurements on data asset maps.
* **FR13**: Perform data quality evaluations on data asset maps.
* **FR14**: Prepare data quality reports on data asset maps for those who request it.

## Metadata users:
* **FR15**: Access metadata and different types of assets, considering the security restrictions they may have.

# Mapping functional requirements into use cases (1:1)
Once all functinal requirements have been identified, we map them in use cases following that one functional requirement will be mapped to one use case (1:1). Since it is required to develop two systems: client and server, for each use case in the client application it will exist also in the server application.
In addition, we will assign three different levels of priority to this use cases, taking into account that Visual Paradigm only allow us to select between high(1), medium(2) or low (3) priority.

# Use Cases
## 1. Configure Project to Create a Data Asset Map

### Actors:
- **Data Owners**

### Description:
Data Owners configure projects to create a data asset map for one or more business processes.

### Precondition:
The Data Owner has access to the project configuration tool.

### Main Steps:
1. Access the project configuration tool.
2. Select the business process to map data assets.
3. Configure the project settings to create the data asset map.
4. Submit the project configuration.

### Postcondition:
A new project is configured with a data asset map for the selected business process.

### Priority: 2
---

## 2. Incorporate Data Stakeholders as Project Collaborators

### Actors:
- **Data Owners**

### Description:
Data Owners select and incorporate Data Stakeholders as project collaborators and assign security requirements.

### Precondition:
The project has been configured, and stakeholders have been identified.

### Main Steps:
1. Identify relevant stakeholders for the project.
2. Incorporate stakeholders as collaborators.
3. Define security permissions for the stakeholders.
4. Submit the changes.

### Postcondition:
Stakeholders are incorporated as collaborators with defined security requirements.

### Priority: 3
---

## 3. Classify and Categorize Data in the Project

### Actors:
- **Data Owners**

### Description:
Data Owners identify, classify, and categorize the data included in the project or approve classifications proposed by other stakeholders.

### Precondition:
Data is proposed to the data map.

### Main Steps:
1. Review the proposed data.
2. Classify and categorize the data according to the project's guidelines.
3. Approve or reject classifications made by other stakeholders.

### Postcondition:
Data is classified and categorized or approved for use in the project.

### Priority: 3
---

## 4. Select Data Sources for the Project

### Actors:
- **Data Owners**

### Description:
Data Owners select data sources from which to identify data for the project.

### Precondition:
The project has been configured.

### Main Steps:
1. Access the data source selection tool.
2. Select appropriate data sources for the project.
3. Submit selected sources for inclusion.

### Postcondition:
Data sources are selected for the project.

### Priority: 3
---

## 5. Approve or Reject Workflow Results

### Actors:
- **Data Owners**

### Description:
Data Owners review and approve or reject the results of the workflows in the project.

### Precondition:
Workflows have been executed, and results are available for review.

### Main Steps:
1. Review the workflow results.
2. Approve or reject the results.
3. Submit the decision.

### Postcondition:
Workflow results are either approved or rejected.

### Priority: 2
---

## 6. Assign Tasks to Stakeholders via Ticketing System

### Actors:
- **Data Owners**

### Description:
Data Owners assign tasks to stakeholders through a ticketing system to manage project execution.

### Precondition:
The project is ongoing, and tasks need to be assigned.

### Main Steps:
1. Access the ticketing system.
2. Assign tasks to appropriate stakeholders.
3. Submit the tasks for execution.

### Postcondition:
Tasks are assigned to stakeholders through the ticketing system.

### Priority: 1
---

## 7. Finalize Projects

### Actors:
- **Data Owners**

### Description:
Data Owners finalize the project after all tasks and workflows are completed.

### Precondition:
The project has completed all required tasks and workflows.

### Main Steps:
1. Review the project status.
2. Confirm all tasks and workflows are completed.
3. Mark the project as finalized.

### Postcondition:
The project is finalized and closed.

### Priority: 1
---

## 8. Propose Data to the Data Map

### Actors:
- **Data Stakeholders**

### Description:
Data Owners and Data Stakeholders propose data to be included in the data map.

### Precondition:
The project is already configured and the data map is accessible.

### Main Steps:
1. Identify relevant data for the map.
2. Propose the data for inclusion in the data map.
3. Submit the proposal for approval.

### Postcondition:
The data is proposed and awaits approval by the Data Owner.

### Priority: 2
---

## 9. Propose Metadata for Identified Data

### Actors:
- **Data Stakeholders**

### Description:
Data Stakeholders propose metadata for identified data using discovery functionalities in data repositories.

### Precondition:
Data is identified, and metadata is required.

### Main Steps:
1. Access the data discovery functionalities.
2. Propose metadata for identified data.
3. Submit metadata proposals for approval.

### Postcondition:
Metadata is proposed and awaits approval.

### Priority: 3
---

## 10. Request Data Quality Reports

### Actors:
- **Data Stakeholders**

### Description:
Data Stakeholders request data quality reports on identified data.

### Precondition:
Data has been identified, and quality reports are required.

### Main Steps:
1. Submit a request for a data quality report.
2. Review the report once generated.

### Postcondition:
Data quality report is generated and accessible to the stakeholder.

### Priority: 1
---

## 11. Manage Access Permissions

### Actors:
- **Security Managers**

### Description:
Security Managers manage access permissions for different types of users based on established security policies.

### Precondition:
Users require access to data assets.

### Main Steps:
1. Identify users who need access.
2. Assign appropriate permissions based on security policies.
3. Submit changes to the access permissions.

### Postcondition:
Users have the necessary permissions to access the required resources.

### Priority: 1
---

## 12. Perform Data Quality Measurements

### Actors:
- **Data Quality Managers**

### Description:
Data Quality Managers perform data quality measurements on data asset maps.

### Precondition:
Data assets are identified, and measurements need to be conducted.

### Main Steps:
1. Access the data asset maps.
2. Perform data quality measurements.
3. Submit the results.

### Postcondition:
Data quality measurements are completed for the asset maps.

### Priority: 1
---

## 13. Perform Data Quality Evaluations

### Actors:
- **Data Quality Managers**

### Description:
Data Quality Managers perform evaluations on data asset maps to assess their quality.

### Precondition:
Data asset maps are available for evaluation.

### Main Steps:
1. Access the data asset maps.
2. Conduct evaluations based on pre-defined procedures.
3. Submit evaluation reports.

### Postcondition:
Data quality evaluations are completed.

### Priority: 2
---

## 14. Prepare Data Quality Reports

### Actors:
- **Data Quality Managers**

### Description:
Data Quality Managers prepare data quality reports for stakeholders who request them.

### Precondition:
A data quality report is requested by a stakeholder.

### Main Steps:
1. Generate the requested data quality report.
2. Submit the report to the requesting stakeholder.

### Postcondition:
Data quality report is prepared and submitted.

### Priority: 2
---

## 15. Access Metadata and Data Assets

### Actors:
- **Metadata Users**

### Description:
Metadata Users access metadata and various data assets based on security restrictions.

### Precondition:
Users have been granted permissions to access metadata.

### Main Steps:
1. Access the metadata and data assets.
2. Consult technical and operational metadata as required.

### Postcondition:
Metadata and data assets are accessed within the security permissions assigned.

### Priority: 1