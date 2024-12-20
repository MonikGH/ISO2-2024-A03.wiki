Quality management in software engineering focuses on delivering products that meet 
user expectations, maintain reliability, and minimize defects and societal costs. Key 
aspects of quality include fitness for use, meeting requirements, reliability, zero defects, 
and minimizing economic impact. According to ISO 9000, quality is the degree to which 
inherent characteristics fulfil requirements. Quality is multidimensional and context
dependent, shaped by specific commitments and constraints. By the way, it is not 
absolute. Effective quality management integrates these aspects into development, 
ensuring products meet technical specifications, user needs, and industry standards. 
In this section, the quality of our project is going to be evaluated.

# Functional Adequacy

Functional adequacy ensures that a software product fully meets user needs by taking into account three key aspects:

- **Functional Completeness:** Includes all required features.
- **Functional Correctness:** Ensures those features work as intended.
- **Functional Adequacy:** The software not only has all necessary features but ensures each one works as expected, providing a system that is both useful and reliable for its users in all its functionalities.

### Functional Completeness
We ensure that all functional requirements specified are implemented and validated. To achieve this:
- We have established different levels of priority for the generated use cases, prioritizing those that will be needed to develop others.
- A 1:1 relation is used to map use cases into iterations, and we track the development of each iteration using a Kanban Board.

  [Use Case Priority Server Application](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#effort-estimation-for-the-server-application-of-the-mdx-cs)

  [Use Case Priority Client Application](https://github.com/MonikGH/ISO2-2024-A03/wiki/Iteration-%230#effort-estimation-for-the-client-application-of-the-mdx-cs)

  ![image](https://github.com/user-attachments/assets/46a23f2c-7226-40f6-804e-590d8bcc0a6b) 

  [Kanban Project](https://github.com/users/MonikGH/projects/2)

### Functional Correctness
JUnit will be applied to create precise unit tests for each function:
- Each test ensures that methods perform accurately under various conditions.
- JUnit enables quick test execution and immediate feedback, allowing us to detect and fix errors early.
- This approach supports regression testing, ensuring new changes don’t impact existing functionality.

### Functional Adequacy
We have defined several types of users:
- Data stakeholders
- Data owners
- Security managers
- Data quality managers
- Metadata users

We ensure that each user has access to the functionalities expected for them.

---

# Portability

Portability ensures that a software product can operate across various environments with minimal modification, focusing on three key aspects:

- **Adaptability:** The software can be adjusted to run effectively in different environments.
- **Capability to Be Installed:** The software can be installed or reinstalled efficiently across diverse platforms.
- **Capability to Be Replaced:** The software can be integrated or exchanged with similar solutions in new environments with minimal effort.

### Adaptability
- Client and server components are designed as modular Maven projects.
- The server is a Spring Boot application providing RESTful services, making it accessible across different client types (web, mobile, desktop).
- Each client adapts to its platform while communicating with a unified server.

### Capability to Be Installed
- Maven’s plugins automate packaging for each platform, creating separate installation packages for the server and clients.
- Maven profiles in `pom.xml` ensure dependencies and configurations are applied for each platform, improving installation across environments.

#### Capability to Be Replaced
- Implementing the server as a REST API allows any client to interact with it as long as it follows the API specifications.
- Clients can be updated or replaced independently of the server, and vice versa.
- Maven’s dependency management ensures consistent versions across modules, maintaining compatibility as features evolve over time.


---

# Security

A security-focused quality model ensures that a software product is functional and designed to protect against potential risks, including unauthorized access. Testing plays a critical role in identifying security breaches during development.

### Key Principles

- **Confidentiality:** Sensitive information is accessible only to authorized users, protected by a three-tier architecture.
- **Integrity:** High-quality data management utilities, such as databases, ensure data accuracy and consistency by preventing unauthorized modifications.
- **Non-Repudiation:** The middleware communicator registers every operation, providing proof of actions to ensure accountability.
- **Responsibility:** Assigns accountability for security-related actions or decisions, ensuring all stakeholders understand their roles.
- **Authenticity:** Verifies the legitimacy of users, systems, and data, ensuring genuine and trustworthy interactions.

By integrating these principles, our software product achieves a higher standard of security and quality.


---

# Reliability

Reliability ensures the system operates dependably, meeting user expectations under various conditions. In a data-centered tool, consistent performance and swift recovery from issues are essential for trust and operational efficiency.

### Key Measures

- **Maturity:** Every part of the system is thoroughly examined and corrected if errors are found, covering both the client and server sides.
- **Availability:** Distributed applications (client and server) are monitored to ensure they work as expected.
- **Fault Tolerance:** The system includes redundancy and failover mechanisms to handle unexpected issues without significant disruptions.
- **Recovery Capacity:** Regular backups and efficient restoration processes enable quick recovery from failures with minimal data loss.