# Software Requirements Specification (SRS)
## JU Campus Security and Incident Management System
 
**Course:** CSE 404 – Software Engineering and ISD Lab, Jahangirnagar University

## 1. Introduction

### 1.1 Purpose
The purpose of this Software Requirements Specification (SRS) is to define the functional and non-functional requirements of the JU Campus Security and Incident Management System, a web-based application developed as part of the Software Engineering Lab course at Jahangirnagar University. The system is intended to modernize and streamline the daily operations of the university's Security Office by replacing the existing offline, paper-based workflow with a centralized, secure, and role-based digital system.

Many security-related activities — incident reporting, visitor management, and emergency situation response — currently rely on manual documentation and older methods. These traditional approaches often lead to delays, inconsistencies, difficulty retrieving historical data, and limited transparency. The proposed system addresses these challenges by providing a secure and consistent platform where authorized users can report incidents, monitor security activities, manage visitor information, and generate reports efficiently.

This SRS document represents a formal agreement between the development team, the project supervisor, and other stakeholders regarding the scope of the system. It specifies what the software must do, the services it will provide, the constraints under which it will operate, and the quality attributes it must satisfy.

By documenting these requirements before development begins, the team reduces misunderstandings, lowers development risk, and ensures a consistent project direction. The document also provides a foundation for system verification and validation: the functional requirements defined in Section 3 will be used to design test cases, verify system behavior, and confirm that the completed application satisfies the agreed specifications.

This SRS focuses solely on **what** the system should do, rather than **how** it will be implemented. Technical implementation details — software architecture, database schema, technology stack, API design, and deployment approach — are outside the scope of this document and will instead be documented in a separate Software Design Document (SDD).


### 1.2 Intended Audience
This SRS is intended for multiple groups of readers, each with different responsibilities and levels of technical expertise. The document is structured so that both technical and non-technical stakeholders can understand the system from their own perspective.

- **Development Team:** The six project members responsible for designing, implementing, and integrating the application will use this document as the primary reference throughout the development cycle. It defines the expected functionality of each module, clarifies system behavior, and establishes a shared understanding of project requirements.
- **Project Supervisor:** The faculty member supervising and evaluating the project will use this document to assess the project's academic quality, completeness, and technical feasibility. The introductory sections give a clear, non-technical overview of the project's objectives and scope, while later sections present detailed requirements suitable for technical evaluation.
- **Quality Assurance (QA) Team:** Members responsible for testing and validation will use the functional requirements, user stories, and acceptance criteria described in this document to prepare test plans and test cases. Each requirement serves as a measurable criterion for verifying correct system behavior.
- **University Security Office and Administrative Stakeholders:** Representatives of the JU Security Office, university administration, and other interested parties may use this document to understand the system requirements. Since these readers may not have a technical background, the introductory sections explain the system's purpose, scope, and overall functionality using accessible language.
- **Future Developers and Maintainers:** Developers working on future versions of the application can use this SRS to understand the original requirements, design intentions, feature boundaries, and rationale behind major functional decisions, simplifying future maintenance and knowledge transfer.

Overall, this document acts as a shared source of truth for everyone involved in the project, ensuring a common understanding of objectives, requirements, and expected outcomes.


### 1.3 Intended Use

### 1.4 Product Scope


### 1.5 Risk Definitions
The following risks have been identified as potential threats to campus security operations. The system requirements defined in this document are designed to reduce or mitigate these risks.

| Risk ID | Risk Description | Potential Impact |
|---|---|---|
| R1 | Unauthorized access to the system by unapproved users | Exposure of sensitive security information and misuse of system functions |
| R2 | Loss or corruption of incident report records | Security incidents may go uninvestigated or unresolved |
| R3 | Failure to track visitor entry and exit records accurately | Unauthorized individuals may remain on campus without detection |
| R4 | Failure to identify restricted visitors during entry | Potential security threats may gain access to campus facilities |
| R5 | Inaccurate or missing vehicle entry records | Difficulty tracking vehicles involved in security incidents |
| R6 | Guard attendance not properly recorded | Lack of accountability and inability to verify guard presence |
| R7 | Incorrect guard scheduling | Security coverage gaps may occur in important campus locations |
| R8 | Unauthorized modification of reports or user information | Loss of data integrity and trustworthiness of system records |
| R9 | System downtime or database failure | Disruption of daily campus security operations |
| R10 | Weak access control mechanisms | Users may gain access to functions beyond their authorized role |

The system shall implement authentication, role-based access control, data validation, and secure data storage mechanisms to minimize these risks.

---

## 2. Overall Description

### 2.1 User Classes and Characteristics
- **Admin:** Full system access. Creates and manages all user accounts, assigns roles, and controls access permissions across the entire system without requiring developer intervention. Monitors user activities and ensures that only authorized personnel can access system resources. Responsible for overall system integrity and audit oversight.
- **Proctor:** Supervisory oversight role. Has read-only visibility into overall campus security activities, including incident reports, visitor records, guard management information, and security summaries. Does not create or modify operational records but uses the system to monitor campus safety and verify that security operations are functioning effectively.
- **Security Officer:** Operational management role. Receives, reviews, assigns, and manages incident reports submitted by users. Updates report statuses, monitors visitor activities, maintains the restricted visitor list, manages guard schedules and attendance records, and configures peak event modes. Does not access system-level configuration reserved for Admin.
- **Guard:** Field patrol role. Views assigned duty schedules, records shift attendance, and performs daily security responsibilities across campus. Submits incident reports for unusual occurrences or security-related events that the Security Officer should be informed about. Can notify the Security Officer if unable to attend an assigned schedule. Guards are not stationed at fixed entry gates.
- **Gate Operator:** Fixed entry/exit point role. Stationed at campus gates and checkpoints. Registers all entrants (visitors, local residents, construction workers, delivery personnel, event guests), records visitor entry and exit, and manages vehicle entry and exit information. Receives immediate warnings when a restricted visitor attempts campus entry. Can notify the appropriate authority when unable to attend duty.
- **Student:** Limited self-service role. Submits incident reports and tracks the status of their own submitted reports. Expects submitted reports to be handled efficiently and transparently by the Security Office. Has no access to visitor management, scheduling, or administrative functions.
- **Visitor / Entrant (External):** Not a direct system user. Data is entered by a Gate Operator on their behalf. Covers diverse categories: one-time guests, residents of areas adjacent to campus, construction and maintenance crew, delivery personnel, prospective students and families during admission season, exam-period visitors, and event attendees.

### 2.2 User Needs


### 2.3 Operating Environment


### 2.4 Constraints


### 2.5 Assumptions


---

## 3. Requirements

### 3.1 Functional Requirements

#### 3.1.1 Submit Reports
> *[Add description here]*

#### 3.1.2 View & Filter Reports
> *[Add description here]*

#### 3.1.3 Assign Report
> *[Add description here]*

#### 3.1.4 Update / Close Report
> *[Add description here]*

#### 3.1.5 Register Visitor
**As a** Gate Operator
**I want** to register visitors and temporary pass holders entering Jahangirnagar University campus
**So that** their identity, purpose of visit, authorization status, and, where applicable, biometric information can be recorded and verified before access is granted.

**Acceptance Criteria**

**FR-5.1 — Registering a Guardian / Parent**
**Given** a guardian or parent arrives at a campus gate to visit a student,
**When** I select "Guardian / Parent" and enter the visitor's name, National ID number, phone number, student name, hall or department, and purpose of visit,
**Then** the system shall generate a unique Visitor ID, store the registration record with a timestamp, and make the visitor eligible for entry processing.

**FR-5.2 — Registering a Guest Visitor or Alumni**
**Given** a guest visitor or alumni arrives to visit a faculty member, office, or attend an official meeting,
**When** I select "Guest Visitor" or "Alumni" and enter the required visitor and host information,
**Then** the system shall generate a unique Visitor ID, store the registration record, and make the visitor eligible for entry processing.

**FR-5.3 — Registering a Construction Worker or Contractor**
**Given** a construction worker or contractor arrives to work on an authorized university project,
**When** I select "Construction Worker" or "Contractor", enter the worker's information, contractor company, project authorization code, assigned work site, and capture the required biometric information,
**Then** the system shall verify that the authorization code belongs to an active university project, verify and securely store the worker's biometric template, generate a Temporary Pass ID, and allow registration only if both the project authorization and biometric verification are successful.

**FR-5.4 — Registering a Delivery Personnel or Vendor / Shop Owner**
**Given** a delivery person or vendor arrives to deliver goods or conduct authorized business on campus,
**When** I select "Delivery Personnel" or "Vendor / Shop Owner", enter the visitor's information, organization, vehicle plate number (if applicable), and intended recipient or destination,
**Then** the system shall store the registration record, associate the visitor with the specified recipient or campus location, and require biometric registration only if the visitor is a recurring vendor or holds a long-term campus access pass.

**FR-5.5 — Registering a Local Resident with a Temporary Pass**
**Given** a local resident regularly uses campus roads to access their home,
**When** I search for the resident using their National ID or Temporary Pass ID,
**Then** the system shall retrieve the pre-registered profile, allow me to verify the resident's identity, capture or verify biometric information if it has not already been enrolled, and record the visit without requiring all information to be entered again.

**FR-5.6 — Registering an Event Participant**
**Given** a university event, admission campaign, or examination period is active,
**When** an event participant presents a valid event pass or registers at the gate,
**Then** the system shall verify the event pass or register the participant, activate Peak Mode when configured, require only the minimum mandatory information, and automatically populate predefined values such as visitor category and purpose of visit.

**FR-5.7 — Biometric Verification Failure**
**Given** biometric verification is required for the selected visitor category,
**When** biometric capture or verification fails,
**Then** the system shall display an appropriate error message and prevent registration until biometric verification is successful or an authorized Security Officer approves an alternative verification method.

**FR-5.8 — Restricted Visitor Detection**
**Given** I am registering a visitor,
**When** the system finds a match in the Restricted Visitor List,
**Then** the system shall immediately display a security warning, block the registration process, notify the Security Officer, and record the attempted registration in the audit log.

**Business Rules:** The Gate Operator shall select a visitor category before registration, from: Guardian/Parent, Guest Visitor, Alumni, Event Participant, Delivery Personnel, Construction Worker, Contractor, Local Resident with Temporary Pass, and Vendor/Shop Owner; mandatory information varies by category; every successful registration generates a unique Visitor ID or Temporary Pass ID with an automatically recorded date and time; pre-registered recurring visitors are retrievable by National ID or Temporary Pass ID; Peak Mode may be activated during admission campaigns or major events; all registrations are checked against the Restricted Visitor List before completion; biometric verification is **mandatory** for Construction Workers, Contractors, and Local Residents with Temporary Passes; **optional or Administrator-configurable** for recurring Vendors/Shop Owners; **not required** for Guardians/Parents, Guest Visitors, Alumni, Event Participants, or one-time Delivery Personnel; biometric templates are securely stored and used only for identity verification and campus security purposes; every biometric verification attempt, successful or failed, is recorded in the audit log.

---
#### 3.1.6 Campus Entry & Exit Management
**As a** Gate Operator
**I want** to record the entry and exit of university community members, visitors, and temporary pass holders
**So that** the university can securely control campus access, maintain an accurate record of individuals currently on campus, and preserve entry and exit history for security, auditing, and emergency response purposes.

**Acceptance Criteria**

**FR-6.1 — Entry of a University Community Member Using Biometric Verification**
**Given** the individual is a registered student, faculty member, officer, or staff member of the university,
**When** the individual authenticates using the biometric device at the campus gate,
**Then** the system shall verify the individual's biometric information, confirm that the account is active, record the entry date, time, and gate location, update the individual's status to "Inside Campus", and grant access.

**FR-6.2 — Exit of a University Community Member**
**Given** a university community member is currently marked "Inside Campus",
**When** the individual authenticates using the biometric device while leaving the campus,
**Then** the system shall verify the individual's biometric information, record the exit date, time, and gate location, and update the individual's status to "Exited".

**FR-6.3 — Entry of a Recurring Visitor Using Biometric Verification**
**Given** a recurring visitor (Construction Worker, Contractor, Local Resident with Temporary Pass, or Recurring Vendor/Shop Owner) has an active registration with enrolled biometric information,
**When** the visitor authenticates using the biometric device,
**Then** the system shall verify the visitor's biometric information, record the entry date, time, and gate location, update the visitor's status to "Inside Campus", and grant access.

**FR-6.4 — Exit of a Recurring Visitor Using Biometric Verification**
**Given** a recurring visitor is currently marked "Inside Campus",
**When** the visitor authenticates using the biometric device while leaving campus,
**Then** the system shall verify the visitor's biometric information, record the exit date, time, and gate location, and update the visitor's status to "Exited".

**FR-6.5 — Recording Entry for a Registered Visitor**
**Given** a visitor has been successfully registered,
**When** I search for the visitor using the Visitor ID, National ID, phone number, or Temporary Pass ID and confirm entry,
**Then** the system shall record the entry date, time, and gate location, and update the visitor's status to "Inside Campus".

**FR-6.6 — Recording Exit for a Registered Visitor**
**Given** a visitor is currently marked "Inside Campus",
**When** I record the visitor's exit,
**Then** the system shall record the exit date, time, and gate location, and update the visitor's status to "Exited".

**FR-6.7 — Visitor Not Registered**
**Given** an individual attempts to enter the campus,
**When** no valid registration or university account exists,
**Then** the system shall deny entry and require visitor registration before entry can be recorded.

**FR-6.8 — Expired Temporary Pass**
**Given** a temporary pass holder attempts to enter the campus,
**When** the temporary pass has expired,
**Then** the system shall deny entry and display an "Expired Temporary Pass" warning message.

**FR-6.9 — Duplicate Entry Attempt**
**Given** an individual is already marked "Inside Campus",
**When** another entry attempt is recorded,
**Then** the system shall prevent the duplicate entry and display a warning indicating that the individual is already inside the campus.

**FR-6.10 — Restricted Visitor Attempts Entry**
**Given** a visitor is listed in the Restricted Visitor List,
**When** an entry attempt is made,
**Then** the system shall display an immediate security alert, block entry, notify the Security Officer, and record the incident in the audit log.

**FR-6.11 — Biometric Verification Failure**
**Given** biometric authentication is required,
**When** biometric verification fails,
**Then** the system shall deny entry, display an appropriate warning message, and allow manual identity verification only by an authorized Gate Operator or Security Officer.

**FR-6.12 — Exit Without Active Entry Record**
**Given** an individual attempts to leave the campus,
**When** no active entry record exists,
**Then** the system shall display an error message and prevent the creation of an invalid exit record.

**FR-6.13 — Admission Day Peak Processing**
**Given** a university admission test or major event is in progress,
**When** a large number of visitors enter or leave the campus,
**Then** the system shall allow the Gate Operator to quickly process entry and exit using Visitor ID, Temporary Pass ID, National ID, or Event Pass, minimize manual data entry, and maintain all required security validations.

**Business Rules:** Students, faculty members, officers, and staff members shall authenticate using biometric verification before entering or leaving the campus; Construction Workers, Contractors, Local Residents with Temporary Passes, and Recurring Vendors/Shop Owners shall authenticate using biometric verification for campus entry and exit; entry shall only be recorded for registered visitors, authorized temporary pass holders, or authenticated university community members; exit shall only be recorded if an active entry record exists; every entry and exit transaction shall record the date, time, gate location, and Gate Operator (where applicable); visitors listed in the Restricted Visitor List shall not be allowed entry without Security Officer approval; temporary pass holders shall only be permitted entry during the validity period of their pass; every successful and failed biometric authentication attempt shall be recorded in the audit log; manual identity verification shall only be permitted by an authorized Gate Operator or Security Officer when biometric verification cannot be completed; the system shall maintain a complete entry and exit history for auditing and security purposes, and a real-time list of individuals currently inside the campus.

---

#### 3.1.7 Restricted Visitor Management
> *[Add description here]*

#### 3.1.8 Vehicle Entry and Exit
> *[Add description here]*

#### 3.1.9 Guard Scheduling
> *[Add description here]*

#### 3.1.10 Guard Attendance
> *[Add description here]*

#### 3.1.11 User Login & Logout
> *[Add description here]*

#### 3.1.12 Role-Based Access Control & Admin User Management
> *[Add description here]*

---

### 3.2 Non-Functional Requirements

