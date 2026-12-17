<div align="center">

# HomeFix Pro

### Intelligent Home Service & Customer Case Management Platform

A CRM-integrated low-code business application that automates
the end-to-end home service lifecycle — from request
classification and technician allocation to job completion,
customer feedback, and operational analytics.

![Zoho Creator](https://img.shields.io/badge/Platform-Zoho_Creator-E42527?style=for-the-badge)
![Deluge](https://img.shields.io/badge/Language-Deluge-2563EB?style=for-the-badge)
![Zoho CRM](https://img.shields.io/badge/Integration-Zoho_CRM-16A34A?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Assisted_Automation-7C3AED?style=for-the-badge)
![Project](https://img.shields.io/badge/Development-Individual-0F172A?style=for-the-badge)

**Business Process Automation · CRM Integration · Intelligent Workflows**

</div>

---

## Overview

HomeFix Pro is a low-code service management application
independently designed and developed using Zoho Creator,
Deluge scripting, and Zoho CRM.

The platform addresses operational challenges faced by
home-service businesses, including fragmented service requests,
manual technician allocation, inconsistent case tracking,
and disconnected customer feedback.

It transforms these activities into a centralized,
automated, and data-driven business workflow.

Rather than functioning as a basic CRUD application,
HomeFix Pro incorporates custom business logic,
workload-aware resource allocation, AI-assisted data
processing, external CRM integration, and event-driven
workflow automation.

---

## Project at a Glance

| Component | Implementation |
| :--- | :--- |
| Application Forms | 6 interconnected forms |
| Operational Reports | 12 reports |
| Automated Workflows | 10 form-triggered workflows |
| Analytics Dashboard | 1 centralized admin dashboard |
| User Roles | Customer, Technician, Administrator |
| AI Capabilities | Keyword extraction, object detection, sentiment analysis |
| External Integration | Zoho CRM Cases |
| Notification System | Automated email communication |
| Development | Independently designed and developed |

---

## Business Problem & Solution

| Business Challenge | HomeFix Pro Solution |
| :--- | :--- |
| Fragmented service requests | Centralized request management |
| Manual technician allocation | Skill and workload-based auto-assignment |
| Unidentified urgent requests | Rule-based priority scoring |
| Inconsistent CRM records | Automated CRM case synchronization |
| Technician workload imbalance | Active job count and availability tracking |
| Manual customer follow-ups | Automated feedback request emails |
| Unaddressed negative feedback | Sentiment and rating-based manager review |
| Limited operational visibility | KPI dashboards and filtered reports |

---

## Key Features

### 1. Intelligent Service Request Management

- Structured customer and service request registration.
- Automatic generation of unique request IDs.
- Issue descriptions, service addresses, preferred visit dates,
  urgency levels, and image attachments.
- Rule-based service category classification.
- Automated priority scoring and resolution deadline calculation.
- Dedicated monitoring of emergency and escalated requests.

### 2. Automated Technician Allocation

Implemented custom Deluge business logic to automate
technician assignment based on:

- Service category and technician skill matching.
- Technician availability.
- Current active job count.
- Workload-based selection.
- Maximum active workload threshold of three jobs.

The system updates technician workload and availability
during assignment and releases capacity after job completion.

### 3. Zoho CRM Integration

Integrated Zoho Creator with Zoho CRM using an authorized
connection named `crm_conn`.

- Automated CRM case creation.
- Customer contact and service case association.
- Storage of corresponding CRM case identifiers.
- Synchronization of service request status with CRM.
- Automatic CRM case closure when a service request
  is marked as completed.

This integration connects operational service management
with customer relationship management.

### 4. AI-Assisted Processing

The application incorporates configured Zoho Creator
AI capabilities alongside custom rule-based automation.

| AI Capability | Application |
| :--- | :--- |
| Keyword Extraction | Extract relevant keywords from issue descriptions |
| Object Detection | Identify objects in uploaded service issue images |
| Sentiment Analysis | Analyze customer feedback comments |
| Rule-Based Classification | Determine service categories and request priority |

The combination of AI properties and deterministic business
rules supports structured request processing and customer
feedback analysis.

### 5. Job Completion & Lifecycle Automation

- Capture job completion details and technician work notes.
- Automatically update service request status.
- Synchronize completion status with Zoho CRM.
- Decrement technician active job count.
- Restore technician availability when capacity permits.
- Trigger post-service customer feedback communication.

### 6. Customer Feedback & Quality Management

- Published feedback form accessible through an email link.
- Customer ratings on a scale of 1–5.
- Structured feedback and comments.
- AI-assisted sentiment analysis.
- Technician performance rating updates.
- Automated technician feedback notifications.
- Manager review flag for ratings of 1 or 2,
  or negative feedback sentiment.

This creates a closed-loop service quality management process.

### 7. Administrative Dashboard & Analytics

A centralized administrative dashboard provides operational
visibility through:

- Open service request count.
- Completed service request count.
- Average customer rating.
- Feedback requiring manager review.
- Service request status visualization.
- Category-wise analytics.
- Technician workload monitoring.
- Emergency and escalated request reports.
- Kanban-based operational tracking.
- Quick actions for customer, technician, and request creation.

### 8. Automated Email Notifications

Event-driven email workflows support communication
throughout the service lifecycle.

- Technician assignment notifications.
- Customer service-related notifications.
- Post-completion feedback request emails.
- Technician feedback and rating notifications.

---

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| Zoho Creator | Low-code application development and hosting |
| Deluge | Custom scripting and business logic |
| Zoho CRM | Customer case management |
| Zoho Creator AI | Keyword extraction, object detection and sentiment analysis |
| Creator Forms & Lookups | Relational data modelling |
| Creator Workflows | Event-driven process automation |
| Creator Pages | Administrative dashboard |
| Creator Reports | Operational analytics and reporting |
| Email Automation | Customer and technician communication |
| Git & GitHub | Application source management |

---

## System Architecture

```mermaid
flowchart TD
    A[Customer] --> D[Zoho Creator Application]
    B[Technician] --> D
    C[Administrator] --> D

    D --> E[Forms and Data Management]
    D --> F[Deluge Workflow Engine]
    D --> G[AI-Assisted Processing]
    D --> H[Dashboard and Reports]

    F --> I[Priority Classification]
    F --> J[Technician Allocation]
    F --> K[Job Completion]
    F --> L[Feedback Processing]

    F --> M[Zoho CRM Integration]
    F --> N[Email Notifications]

    M --> O[CRM Contacts and Cases]
    L --> P[Manager Review]
```

The architecture combines visual application components
with programmable business logic and external integrations,
without requiring a separately managed frontend,
backend, or database server.

---

## End-to-End Business Workflow

```mermaid
flowchart TD
    A[Service Request Submitted] --> B[Issue Classification]
    B --> C[Priority Score and Due Time]
    C --> D[Technician Skill and Availability Check]
    D --> E[Technician Assignment]
    E --> F[CRM Case Creation and Notification]
    F --> G[Service Execution]
    G --> H[Job Completion]
    H --> I[CRM Case Closure]
    H --> J[Technician Workload Release]
    H --> K[Customer Feedback Email]
    K --> L[Rating and Sentiment Analysis]
    L --> M{Manager Review Required?}
    M -->|Yes| N[Flag for Manager Review]
    M -->|No| O[Store Feedback]
```

---

## Data Model

The application uses six interconnected forms with
lookup-based relationships.

| Entity | Responsibility |
| :--- | :--- |
| `Customer` | Customer identity and contact information |
| `Service_Request` | Central service request and lifecycle tracking |
| `Service_Categories` | Service categories, charges and resolution rules |
| `Technician_Profile` | Technician skills, availability, workload and ratings |
| `Job_Completion` | Completed service records and work notes |
| `Service_Feedback` | Customer ratings, comments and review flags |

### Entity Relationships

```mermaid
erDiagram
    CUSTOMER ||--o{ SERVICE_REQUEST : submits
    SERVICE_CATEGORIES ||--o{ SERVICE_REQUEST : classifies
    SERVICE_CATEGORIES ||--o{ TECHNICIAN_PROFILE : categorizes
    TECHNICIAN_PROFILE o|--o{ SERVICE_REQUEST : handles
    SERVICE_REQUEST ||--o| JOB_COMPLETION : records
    SERVICE_REQUEST ||--o{ SERVICE_FEEDBACK : receives
    CUSTOMER ||--o{ SERVICE_FEEDBACK : provides
    TECHNICIAN_PROFILE ||--o{ SERVICE_FEEDBACK : receives
```

---

## Workflow Automation

Ten form-triggered workflows implement the application's
core business processes.

| Workflow | Responsibility |
| :--- | :--- |
| Auto Assign Technician | Assign eligible technicians based on skills and workload |
| Release Technician on Completion | Update workload and availability |
| Classification Priority | Classify requests and calculate priority |
| CRM Create | Create or associate CRM records |
| Mail | Automate service-related communication |
| CRM Status Sync | Synchronize Creator and CRM case status |
| Feedback Request | Send post-completion feedback links |
| Feedback Processing | Process ratings, sentiment and review flags |
| Technician Email | Send technician notifications |
| Job Completion Status | Update service request completion status |

---

## Operational Reports

The application includes 12 operational reports
supporting administration, monitoring, and decision-making.

| Report | Purpose |
| :--- | :--- |
| Service Categories List | Manage service categories |
| Customer List | Maintain customer records |
| All Technician Profiles | Manage technician information |
| All Service Feedback | Monitor customer satisfaction |
| All Service Requests | Track service requests |
| Service Request Details | Inspect individual request information |
| Emergency Requests | Identify requests with priority score 100 |
| Open Requests | Monitor incomplete requests |
| Technician Workload | Track technician capacity |
| Escalated Requests | Monitor escalated service cases |
| Kanban Report | Visualize technician-based work allocation |
| Job Completion Report | Review completed service records |

---

## User Roles

| Customer | Technician | Administrator / Manager |
| :--- | :--- | :--- |
| Service request submission | Receive job assignments | Manage service operations |
| Service-related communication | Perform assigned services | Manage customers and technicians |
| Submit ratings and feedback | Record job completion | Monitor workload and requests |
| Access published feedback form | Receive feedback notifications | Review analytics and flagged feedback |

The application uses configured Zoho Creator permission
profiles and private operational fields to support
role-oriented access.

---

## Engineering Highlights

This project demonstrates practical implementation of:

- **Business Process Automation:** Translating manual business
  operations into automated digital workflows.

- **Algorithmic Decision-Making:** Implementing rule-based
  classification, priority scoring, and resource allocation.

- **Event-Driven Architecture:** Executing business logic
  through form submissions and status changes.

- **CRM Integration:** Connecting application records with
  an external customer relationship management platform.

- **Relational Data Modelling:** Designing interconnected
  entities using lookup-based relationships.

- **AI Integration:** Incorporating text, image, and sentiment
  processing capabilities into business workflows.

- **Data Analytics:** Developing KPI dashboards and
  operational reports for decision-making.

- **Access Control:** Configuring role-oriented permissions
  and private operational fields.

- **Software Engineering:** Requirement analysis, system design,
  implementation, testing, debugging, and documentation.

---

## Testing & Validation

The project documentation covers functional testing
and debugging of the following scenarios:

- Customer registration and service request submission.
- Request classification and priority calculation.
- Technician assignment and availability management.
- CRM case creation and status synchronization.
- Job completion and technician workload release.
- Customer feedback request generation.
- Feedback sentiment and manager review rules.
- Dashboard KPI calculations.

Deluge workflows incorporate null checks and explicit
field references to improve reliability and maintainability.

---

## Getting Started

### Prerequisites

- Zoho Creator account.
- Zoho CRM account for CRM-integrated workflows.
- Required application import and configuration permissions.

### Application Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/MridhulaDevi/HOMEFIX_PRO---Low-Code-Apllication.git
   ```

2. Locate the exported `.ds` application definition.

3. Import the application definition into Zoho Creator
   using its supported application import option.

4. Configure and authorize the Zoho CRM connection
   named `crm_conn`.

5. Review email sender settings, published feedback links,
   permission profiles, and environment-specific values.

6. Populate service categories, customer records,
   and technician profiles.

7. Submit a sample service request to evaluate
   the end-to-end workflow.

> This is a Zoho Creator application, not a conventional
> locally executable web application. CRM authorization,
> published links, AI feature availability, and permissions
> may require configuration in the target Zoho environment.

---

## Repository Contents

The repository contains the exported Zoho Creator
application definition (`.ds`).

The application definition represents the project's:

- Form schemas and field configurations.
- Data relationships.
- Deluge business logic.
- Workflow definitions.
- Report configurations.
- Dashboard components.
- AI property configurations.

External connections and environment-specific settings
may require separate authorization after import.

---

## Application Preview

[View HomeFix Pro on Zoho Creator](https://creatorapp.zoho.in/mridhuladevi.m.2024.cse_r826/environment/development/homefix-pro#Admin_dashboard)

> Application access may require Zoho authentication
> and appropriate permissions.

---

## Business Value

HomeFix Pro is designed to help service-oriented businesses:

- Reduce repetitive manual coordination.
- Improve technician resource utilization.
- Maintain consistent service and CRM records.
- Prioritize critical customer requests.
- Improve visibility into operational performance.
- Establish structured customer feedback mechanisms.
- Support data-driven service quality improvements.

---

## Future Enhancements

- Location-based technician assignment.
- Intelligent technician route optimization.
- Predictive service demand analytics.
- Dedicated customer self-service portal.
- Advanced SLA monitoring and escalation.
- Enhanced scheduling and resource optimization.
- Multi-branch service management.

---

## Skills Demonstrated

`Low-Code Application Development`
`Deluge Scripting`
`Business Process Automation`
`CRM Integration`
`Workflow Engineering`
`Relational Data Modelling`
`AI Integration`
`Resource Allocation`
`Dashboard Development`
`Operational Analytics`
`Software Testing`
`System Design`

---

## Developer

**Mridhula Devi M**

B.E. Computer Science and Engineering  
Rajalakshmi Engineering College, Chennai

Software Development | Low-Code Engineering |
Process Automation | Enterprise Application Development

[Portfolio](https://mridhuladevi.github.io) ·
[LinkedIn](https://www.linkedin.com/in/mridhula-devi-m-123bb92a6) ·
[GitHub](https://github.com/MridhulaDevi) ·
[Email](mailto:mridhuladevi29@gmail.com)

---

<div align="center">

**Designed and developed independently by Mridhula Devi M**

*Transforming manual business operations into intelligent,
automated digital workflows.*

</div>
