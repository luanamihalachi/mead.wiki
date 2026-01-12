# Architecture

## Overview

MEAD follows a **service-oriented architecture** designed to clearly separate concerns, improve maintainability, and support explainable decision-making.

The system is composed of:
- a web-based frontend
- multiple backend services with distinct responsibilities
- a semantic data storage layer

This architecture allows each component to evolve independently while maintaining clear communication boundaries.

---

## High-Level Architecture

At a high level, MEAD consists of the following layers:

1. **Frontend (Client Layer)**
2. **Backend Services (Application Layer)**
3. **Semantic Storage (Data Layer)**

The frontend communicates with backend services via REST APIs.  
Backend services may interact with each other and with the semantic storage layer.

---

## Frontend Layer

The frontend is a web application responsible for:
- user interaction
- data visualization
- initiating requests to backend services

Key characteristics:
- Built using React
- Consumes REST APIs exposed by backend services
- Focuses on clarity and ease of use for educational purposes

End users interact only with this layer.

---

## Backend Services Layer

The backend is composed of multiple services, each with a well-defined responsibility:

- **Country Service**
  - Manages country-related data
  - Provides contextual information about countries

- **Disease Service**
  - Manages disease and condition-related data
  - Provides descriptive information about diseases

- **Risk Assessment Service**
  - Connects countries and diseases
  - Computes disease risk scores using rule-based logic
  - Produces human-readable explanations (“why” a score was assigned)
  - Persists assessment results in the semantic storage layer

Services communicate using RESTful APIs and exchange data in JSON format.

---

## Semantic Storage Layer

MEAD uses a semantic data layer based on RDF to store and query structured knowledge.

- Implemented using **Apache Jena Fuseki**
- Stores:
  - disease risk assessment results
  - semantic descriptions of diseases beyond hardcoded application data
  - country-related contextual information
- Supports querying through **SPARQL**

This layer enables explainability, reuse of computed assessments, and future extensibility.

---

## Data and Control Flow

A typical interaction flow is as follows:

1. The user selects a country or a disease in the frontend.
2. The frontend sends a request to either the Condition Service or the Geographical Service to get information about a disease or a country.
3. The frontend displays information about the condition/country select.
4. In the right upper corner of the page the user can search for a country/disease to see details about the disease in the context of the country.
5. The frontend sends a request to the Risk Assessment Service.
6. The Risk Assessment Service:
   - retrieves necessary data from Country and Disease services,
   - applies rule-based logic to compute a risk score,
   - generates an explanation for the result,
   - stores the assessment in Fuseki.
7. The computed result and explanation are returned to the frontend.
8. The frontend displays the information to the user.

---

## Architectural Considerations

The architecture was designed with the following considerations in mind:

- **Modularity**: each service has a single responsibility
- **Explainability**: scoring logic is transparent and traceable
- **Scalability**: services can be extended independently
- **Educational focus**: clarity prioritized over complexity

---

**Tags:** project, infoiasi, wade, web
