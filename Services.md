# Services

This page describes the backend services that compose the MEAD application.  
Each service has a well-defined responsibility and exposes a REST API consumed by the frontend or by other services.

The services are designed following a service-oriented approach to ensure modularity, clarity, and scalability.

---

## Geographical Service

### Responsibility

The Geographical Service is responsible for managing country-related data.

It provides:
- basic information about countries
- contextual attributes relevant for disease analysis

This service does **not** perform disease-related logic or risk assessment.

### Example Responsibilities
- Retrieve country details by identifier
- Expose country-related contextual data to other services

### Data Sources
- **Wikidata**
- Cached country information to reduce repeated external queries

---

## Condition Service

### Responsibility

The Condition Service manages disease and condition-related information.

It provides:
- descriptive information about diseases
- additional semantic data retrieved from the knowledge base

The service focuses on **information**, not on scoring or prediction.

### Example Responsibilities
- Retrieve disease details by selecting one of the available diseases
- Provide descriptive and contextual disease data

### Data Sources
- Internal datasets
- **Wikidata**

---

## Risk Assessment Service

### Responsibility

The Risk Assessment Service is the core analytical component of MEAD.

It is responsible for:
- connecting countries and diseases
- computing disease risk scores using rule-based logic
- generating human-readable explanations for each assessment
- persisting assessment results in the semantic storage layer

### Example Responsibilities
- Compute risk score for a given country and disease
- Explain why a certain risk level was assigned
- Store and retrieve assessment results

### Data Sources
- Apache Jena Fuseki

---

## Service Communication

- Services expose **RESTful APIs**
- Data is exchanged using **JSON**
- The frontend interacts with the services as necessary

---

## Relation to API Documentation

The REST endpoints exposed by these services are documented separately as part of the **OpenAPI** deliverable.

Details about request/response formats and usage examples are referenced in the project repository and will be expanded as development progresses.

---

**Tags:** project, infoiasi, wade, web
