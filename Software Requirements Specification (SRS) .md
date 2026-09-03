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

This SRS is created for all stakeholders involved in the development of the JU Campus Security and Incident Management System, including the development team, project supervisor, QA team, University Security Office, and prospective system maintainers.

- The **development team** will use this SRS throughout system design and development.
- The **QA team** will use it to prepare and perform tests, ensuring that all system requirements have been met.
- The **project supervisor** will use it to track development progress and confirm the project stays within scope.
- The **University Security Office** will use it to verify that the system satisfies the security management requirements of the university.
- **Prospective system maintainers** may use it to learn about the system and to perform future maintenance.

Overall, this SRS is the primary reference document throughout the software development lifecycle (SDLC) of this project.

### 1.4 Product Scope

The JU Campus Security and Incident Management System (CSIMS) is an online application developed to facilitate the management of security operations at Jahangirnagar University. The primary goal of the product is to automate the currently manual methods of security operation management and provide a digital solution that allows security tasks to be performed more effectively and securely.

The system consists of four main modules:

1. **Incident Reporting** — submission, assignment, investigation, and resolution of security-related reports.
2. **Visitor & Vehicle Entry Management** — visitor registration, restricted visitor management, campus entry/exit, and vehicle entry/exit.
3. **Guard Management** — guard duty scheduling and attendance tracking.
4. **Authentication & User Management** — login, session management, and role-based access control.

The product is intended for use by administrators, security officers, security guards, gate operators, students, proctors, and other authorized university members, each with a specific role in the system. The system stores all information related to incidents, visitor and vehicle data, guard schedules and attendance, and user accounts in a central database.

The primary aim of the project is to make campus security management more organized and effective by automating existing processes and providing timely, accurate information to authorized users.

The product will be used exclusively within the boundaries of Jahangirnagar University and is focused only on the software aspects of security management. It will **not** include hardware elements such as CCTV cameras, nor will it integrate with any law enforcement agency. Biometric capture devices at gate checkpoints are included as part of the system's operating environment, since they are required to verify community members and recurring visitors during registration and campus entry/exit (see Features 5 and 6, and Section 2.3.1). The design is intended to be modular so that new features can be added in the future.

### 1.5 Risk Definitions

The following risks have been identified as potential threats to campus security operations. The system requirements defined in this document are designed to reduce or mitigate these risks.

| Risk ID | Risk Description                                           | Potential Impact                                                          |
| ------- | ---------------------------------------------------------- | ------------------------------------------------------------------------- |
| R1      | Unauthorized access to the system by unapproved users      | Exposure of sensitive security information and misuse of system functions |
| R2      | Loss or corruption of incident report records              | Security incidents may go uninvestigated or unresolved                    |
| R3      | Failure to track visitor entry and exit records accurately | Unauthorized individuals may remain on campus without detection           |
| R4      | Failure to identify restricted visitors during entry       | Potential security threats may gain access to campus facilities           |
| R5      | Inaccurate or missing vehicle entry records                | Difficulty tracking vehicles involved in security incidents               |
| R6      | Guard attendance not properly recorded                     | Lack of accountability and inability to verify guard presence             |
| R7      | Incorrect guard scheduling                                 | Security coverage gaps may occur in important campus locations            |
| R8      | Unauthorized modification of reports or user information   | Loss of data integrity and trustworthiness of system records              |
| R9      | System downtime or database failure                        | Disruption of daily campus security operations                            |
| R10     | Weak access control mechanisms                             | Users may gain access to functions beyond their authorized role           |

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

The following user needs have been identified for CSIMS. These needs directly drive the functional requirements defined in Section 3.

**Admin** needs the ability to create and manage user accounts, assign roles, and control access permissions without requiring developer intervention. The Admin also needs to monitor user activities and ensure that only authorized personnel can access system resources.

**Proctor** needs visibility into overall campus security activities. The Proctor requires access to incident reports, visitor records, guard management information, and security summaries to monitor campus safety and ensure that security operations are functioning effectively.

**Security Officer** needs a centralized platform to receive, review, assign, and manage incident reports submitted by users. They need the ability to update report statuses, monitor visitor activities, maintain restricted visitor records, and manage guard schedules and attendance records efficiently.

**Guard** needs a simple interface to view assigned schedules, record attendance, and perform daily security responsibilities. Guards need clear information about their duties and assigned working hours, the ability to notify the Security Officer if unable to attend an assigned schedule, and a way to report any unusual occurrence or security-related incident.

**Gate Operator** needs a fast and efficient way to register visitors, record visitor entry and exit, and manage vehicle entry and exit information. They also need immediate warnings when a restricted visitor attempts to enter the campus, and the ability to notify the appropriate authority when unable to attend duty.

**Student** needs a straightforward mechanism to submit incident reports and track the status of submitted reports, and expects reports to be handled efficiently and transparently by the Security Office.

Overall, users require a secure, reliable, and easy-to-use system that improves campus safety, reduces manual paperwork, and provides accurate records of security-related activities.

### 2.3 Operating Environment

#### 2.3.1 Hardware Platform

- **Desktop Computers:** Intel Core i3 processor or equivalent, 4 GB RAM, 128 GB SSD or higher.
- **Laptop Computers:** Intel Core i3 processor or equivalent, 4 GB RAM, 128 GB SSD or higher.
- **Mobile Devices:** Android devices running Android 9.0 and above, and iOS devices running iOS 13 and above.
- **Biometric Devices (Gate Checkpoints):** Fingerprint or equivalent biometric capture devices connected to Gate Operator workstations, required for enrolling and verifying community members and recurring visitors (Construction Workers, Contractors, Local Residents with Temporary Passes, Recurring Vendors/Shop Owners) during registration and campus entry/exit (see Features 5 and 6).

#### 2.3.2 Operating System and Versions

- **Windows:** Windows 10 (64-bit) and Windows 11 (64-bit)
- **macOS:** macOS Catalina (10.15) and above
- **Linux:** Ubuntu 20.04 LTS and above
- **Mobile Platforms:** Android 9.0 and above, iOS 13 and above

#### 2.3.3 Software Components and Applications

The system shall operate through modern web browsers, including Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari (latest stable versions of each). No additional software installation shall be required other than a supported web browser.

#### 2.3.4 Database Compatibility

The system shall utilize **MySQL 8.0 or above**. The database shall provide persistent storage for incident reports, visitor records, vehicle information, guard schedules, attendance records, and user accounts.

#### 2.3.5 Interoperability

The system shall use RESTful APIs and JSON data interchange standards to facilitate communication between the frontend, backend, and database components. The architecture shall support future integration with third-party university systems, if required.

#### 2.3.6 Network Requirements

The system shall require a stable Internet or university intranet connection for normal operation.

- Minimum recommended bandwidth: 5 Mbps
- Supported connections: Ethernet and Wi-Fi
- The system shall support simultaneous access by multiple authorized users.

#### 2.3.7 Security Considerations

- TLS/SSL encryption for secure data transmission
- Role-Based Access Control (RBAC) for authorized system access
- Password hashing and secure authentication mechanisms
- Compatibility with standard firewall and network security solutions
- Audit logging for critical security-related activities, including restricted visitor management and user administration

### 2.4 Constraints

#### 2.4.1 Role-Based Access Restriction

Users shall only be able to access functions and data permitted for their assigned role. All access control shall be enforced on the server side.

#### 2.4.2 Institutional Email Verification

Student and teacher accounts shall only be created using valid university institutional email addresses. During registration, the system shall verify the entered email against the university's authorized user database before allowing account creation. Administrative accounts (Admin, Security Officer, Proctor, Gate Operator, and Guard) shall be created and managed by the Admin.

#### 2.4.3 Campus-Only Deployment

The system is intended for deployment within Jahangirnagar University's internal network environment and is not designed for multi-campus operation.

#### 2.4.4 Digital-Only Operation

The system shall operate entirely through a web browser and shall not require physical security hardware such as biometric devices or RFID readers.

#### 2.4.5 Fixed User Roles

The system shall support only the predefined roles:

- Admin
- Security Officer
- Gate Operator
- Guard
- Student
- Proctor

#### 2.4.6 Predefined Checkpoints

Guard scheduling shall be performed only for checkpoints that have been created and maintained by the Admin.

#### 2.4.7 Automatic Scheduling Dependency

Daily roster generation depends on the availability of active guards and checkpoints stored in the database. The system cannot guarantee full coverage if available personnel are insufficient.

#### 2.4.8 Internet/Network Dependency

Users must have access to the university network and the application server to use system functionality, including notifications and real-time updates.

#### 2.4.9 Session-Based Authentication

Authentication shall be session-based and users must log in using valid credentials issued by the Admin.

#### 2.4.10 Password Security

Passwords shall never be stored in plaintext and must be protected using one-way hashing mechanisms.

#### 2.4.11 Attachment Restrictions

Incident report attachments shall be limited to supported file types and maximum file sizes defined by the system administrator.

#### 2.4.12 No Payroll or HR Functions

The system shall not manage employee salaries, payroll processing, promotions, recruitment, or other human resource activities.

#### 2.4.13 No Analytics Module

Advanced analytics, predictive reporting, and statistical dashboards are outside the scope of the current system.

#### 2.4.14 Real-Time Notification Dependency

Real-time notifications require an active connection between the client and server. Delayed delivery may occur if the user is offline.

#### 2.4.15 Historical Data Preservation

Deactivated users shall not be removed from historical records to preserve audit trails and operational history.

---

### 2.5 Assumptions

#### 2.5.1 User Information Availability

It is assumed that the university maintains accurate records of authorized users, including their institutional email addresses and role information, for account verification and management.

#### 2.5.2 Reliable Network Access

It is assumed that users have access to the university network and a web browser when using the system.

#### 2.5.3 Accurate Data Entry

It is assumed that users enter accurate and truthful information when submitting incident reports, visitor records, vehicle records, attendance data, and scheduling updates.

#### 2.5.4 Defined Checkpoints Exist

It is assumed that all security checkpoints are defined and maintained by the Admin before roster generation takes place.

#### 2.5.5 Guard Availability Is Updated

It is assumed that guard availability, leave status, activation status, and temporary assignments are updated in the system before roster generation.

#### 2.5.6 Sufficient Personnel Records Exist

It is assumed that all active guards and temporary personnel are properly registered in the database before being scheduled.

#### 2.5.7 Notification Service Availability

It is assumed that the notification service and server infrastructure are operational when real-time notifications are generated.

#### 2.5.8 Security Policies Remain Stable

It is assumed that the university's security procedures, reporting workflow, and role responsibilities remain generally unchanged during system operation.

#### 2.5.9 System Clock Accuracy

It is assumed that the server date and time are correctly maintained, as scheduling, attendance, notifications, and audit logs depend on accurate timestamps.

#### 2.5.10 Database Availability

It is assumed that the database server is available and functioning properly during normal system operation.

#### 2.5.11 Valid Login Credentials

It is assumed that all users are provided with valid login credentials through the system's registration or account provisioning process before attempting to access the system.

---

## 3. Requirements

### 3.1 Functional Requirements

#### 3.1.1 Submit Reports

>

**As an** authorized user
**I want** to submit a security-related report with sufficient detail and supporting evidence
**So that** the appropriate authority can review the information, investigate the issue, take necessary action, and maintain an official record of the event.

Students submit _Incident Reports_ (theft, harassment, suspicious activity, vandalism, accidents, etc.); Gate Operators submit _Gate Security Reports_ (unauthorized entry attempts, visitor irregularities, gate violations); Security Officers submit _Operational_ and _Investigation Reports_ (investigation documentation, patrol outcomes, case resolutions).

**Acceptance Criteria**

**FR-1.1 — Successful Report Submission**
**Given** an authenticated user has permission to submit reports,
**When** the user completes all required fields and selects Submit,
**Then** the system shall generate a unique Report ID, save the report, assign the status **Submitted**, record the submission timestamp, and notify the responsible Security Officer.

**FR-1.2 — Missing Required Information**
**Given** the user is submitting a report,
**When** one or more mandatory fields are incomplete,
**Then** the system shall prevent submission, highlight the missing fields, and display descriptive validation messages.

**FR-1.3 — Upload Supporting Evidence**
**Given** the report includes supporting images or documents,
**When** the uploaded files satisfy the permitted file type and size restrictions,
**Then** the system shall securely store the attachments and associate them with the submitted report.

**FR-1.4 — Invalid Attachment**
**Given** the user uploads an unsupported file format or an oversized attachment,
**When** validation occurs,
**Then** the system shall reject the attachment, explain the reason for rejection, and allow the user to upload another valid file.

**FR-1.5 — Duplicate Report Detection**
**Given** a similar report has recently been submitted,
**When** another user submits substantially similar information,
**Then** the system shall warn the user about the possible duplicate while allowing submission if the user confirms it represents a separate incident.

**FR-1.6 — Report Assigned for Investigation**
**Given** a new report has been submitted,
**When** a Security Officer reviews the report,
**Then** the system shall assign the report to an investigating officer and update its status to **Under Investigation**.

**FR-1.7 — Report Returned for Revision**
**Given** a submitted report contains incomplete or unclear information,
**When** the Security Officer requests additional information,
**Then** the system shall change the report status to **Revision Required**, notify the original submitter, and allow the report to be updated and resubmitted.

**FR-1.8 — Report Resolved**
**Given** an investigation has been completed,
**When** the Security Officer closes the report,
**Then** the system shall update the report status to **Resolved**, record the resolution details, reviewing officer, and closure timestamp, and notify the original submitter.

**FR-1.9 — View My Reports**
**Given** the authenticated user has previously submitted reports,
**When** the user accesses My Reports,
**Then** the system shall display all reports submitted by that user, including the Report ID, report type, submission date, priority level, and current status.

**FR-1.10 — Report Editing Restriction**
**Given** a report is currently Under Investigation or Resolved,
**When** the original submitter attempts to edit the report,
**Then** the system shall prevent modification unless the report has been returned for revision by a Security Officer.

**FR-1.11 — Unauthorized Report Access**
**Given** a user attempts to access another user's restricted report,
**When** authorization is verified,
**Then** the system shall deny access, record the attempt in the audit log, and display an authorization error without revealing report information.

**FR-1.12 — Emergency Report Handling**
**Given** a submitted report is classified as High Priority or Emergency,
**When** the report is successfully submitted,
**Then** the system shall immediately notify all available Security Officers and place the report at the top of the investigation queue.

**FR-1.13 — Network Failure During Submission**
**Given** the user is submitting a report,
**When** a temporary network interruption occurs before submission is completed,
**Then** the system shall preserve the entered information where possible, prevent duplicate report creation, and allow the user to retry submission after the connection is restored.

**FR-1.14 — System Audit Logging**
**Given** a report is created, updated, submitted, assigned, reviewed, resolved, or returned for revision,
**When** the action is completed,
**Then** the system shall record the responsible user's identity, action performed, timestamp, and affected Report ID in the audit log.

**Business Rules:** Only authenticated and authorized users may submit reports; every report shall be assigned a unique Report ID and associated with its submitter and submission timestamp; reports may include supporting evidence such as images or PDF documents; reports shall remain editable only until they enter the review process unless returned for revision; every report shall be permanently archived and included in the system audit history; Security Officers shall be responsible for reviewing, assigning, updating, and resolving submitted reports.

---

#### 3.1.2 View & Filter Reports

**As an** authorized user
**I want** to search, filter, and view submitted reports
**So that** I can quickly locate relevant information, monitor report progress, and make informed decisions without manually browsing large amounts of data.

**Acceptance Criteria**

**FR-2.1 — View Report Dashboard**
**Given** the user has successfully logged into the system,
**When** the user navigates to the Reports Dashboard,
**Then** the system shall display all reports accessible to that user's role.

**FR-2.2 — Filter Reports by Status**
**Given** multiple reports exist,
**When** the user selects a report status such as Submitted, Under Investigation, Revision Required, or Resolved,
**Then** the system shall display only reports matching the selected status.

**FR-2.3 — Filter Reports by Category**
**Given** reports belong to different categories,
**When** the user selects one or more categories,
**Then** the system shall display only reports belonging to those categories.

**FR-2.4 — Search Reports**
**Given** multiple reports are stored in the system,
**When** the user searches using a Report ID, report title, keyword, or location,
**Then** the system shall display all matching reports.

**FR-2.5 — Filter Reports by Date Range**
**Given** reports exist across multiple dates,
**When** the user specifies a start date and end date,
**Then** the system shall display reports submitted within the selected period.

**FR-2.6 — View Report Details**
**Given** a report appears in the search results,
**When** the user selects the report,
**Then** the system shall display the complete report, including description, attachments, status history, assigned Security Officer, reviewer comments, and timestamps.

**FR-2.7 — Student Views Own Reports**
**Given** a student has previously submitted reports,
**When** the student accesses My Reports,
**Then** the system shall display only reports submitted by that student.

**FR-2.8 — Security Officer Views High-Priority Reports**
**Given** multiple reports with different priority levels exist,
**When** the Security Officer filters reports by High Priority,
**Then** the system shall display all unresolved high-priority reports sorted by submission time.

**FR-2.9 — Unauthorized Report Access**
**Given** a user attempts to access a report outside their permission level,
**When** authorization is verified,
**Then** the system shall deny access and display an authorization error without exposing report information.

**FR-2.10 — No Matching Reports**
**Given** no reports satisfy the selected search or filter criteria,
**When** the search is performed,
**Then** the system shall display a message indicating that no matching reports were found.

**FR-2.11 — Sort Reports**
**Given** multiple reports are displayed,
**When** the user chooses a sorting option such as Newest First, Oldest First, Highest Priority, or Recently Updated,
**Then** the system shall reorder the displayed reports accordingly.

**FR-2.12 — Export Filtered Reports**
**Given** a filtered report list is displayed,
**When** an authorized Security Officer or Administrator selects Export,
**Then** the system shall generate a downloadable report containing only the currently filtered results.

**FR-2.13 — View Report Status Timeline**
**Given** a report has undergone multiple status changes,
**When** the user opens the report details,
**Then** the system shall display a chronological timeline showing status updates, reviewer actions, timestamps, and assigned officers.

**FR-2.14 — Real-Time Report Updates**
**Given** the Report dashboard is open,
**When** a report's status is updated by a Security Officer,
**Then** the dashboard shall automatically refresh the affected report without requiring a manual page reload.

**FR-2.15 — Audit Logging**
**Given** an authorized user views or exports report information,
**When** the action is completed,
**Then** the system shall record the user's identity, action performed, timestamp, and accessed report information in the system audit log.

**Business Rules:** Users shall only view reports permitted by their assigned role; Students may access only their own submitted reports; Gate Operators may access only gate-related reports and reports explicitly shared with their role; Security Officers and Administrators may access all reports; reports shall not be permanently deleted from the system; filtering and searching shall not modify report data; all report access activities shall be recorded in the audit log.

---

#### 3.1.3 Assign Report


**As a** Head Security Officer
**I want** to assign incident reports to the appropriate security officer
**So that** each reported incident can be investigated by the responsible personnel and resolved efficiently.

**Acceptance Criteria**

**FR-3.1 — Head Security Officer Authorization**
**Given** a user attempts to access the incident assignment functionality, 
**When** the system verifies the user's role and privileges, 
**Then** only an authorized Head Security Officer shall be permitted to assign or reassign incident reports, and unauthorized users shall be denied access.

**FR-3.2 — Assigning a Pending Report**
**Given** a report that is just created and its status is Pending,
**When** I assign the report to the selected security officer or response team,
**Then** the report shall be assigned to the designated officer, the status shall change from Pending to Assigned, the date and time of assignment shall be stored, and the designated officer shall be informed of the new task.

**FR-3.3 — Checking Officer Availability**
**Given** the Head Security Officer wants to assign an incident report,
**When** the system retrieves the active security officers,
**Then** the system shall indicate whether each officer is available based on their current active assignments, and an officer with an active assignment shall be considered unavailable.

**FR-3.4 — Reassigning an Assigned Report**
**Given** the report is already assigned,
**When** I choose another security officer for reassignment,
**Then** the officer assigned to the report shall be updated, the reassignment data (former assignee, new assignee, date and time, reason) shall be saved, and the new assignee shall be informed of the new task.

**FR-3.5 — Reassignment Reason Requirement**
**Given** a report is already assigned to a security officer,
**When** I attempt to reassign the report to another officer,
**Then** a reason for the reassignment shall be required, and the reassignment shall not take place if no reason is provided.

**FR-3.6 — Valid Officer Assignment**
**Given** I select a security officer for an incident report,
**When** the system validates the selected officer,
**Then** the assignment shall only proceed if the selected user is an active Security Officer and is eligible to receive the report.

**FR-3.7 — No Assigning or Reassigning a Closed Report**
**Given** the report status is Closed,
**When** I try to assign or reassign the report,
**Then** a warning message shall appear on the screen and the assignment shall not take place.

**FR-3.8 — Looking at Assignment History**
**Given** a report is assigned,
**When** I view the report details,
**Then** the system shall display the name of the assigned officer, the current status of the report (Assigned, Under Investigation, Resolved, Closed), the date and time of assignment, and the full assignment history.

**FR-3.9 — Assignment and Reassignment Audit Logging**
**Given**an incident report is successfully assigned or reassigned,
**When**the assignment operation is completed,
**Then** the system shall record the operation in the audit log, including the user performing the action and the details of the assignment or reassignment.

**Business Rules:** Assignment or reassignment of an incident report is allowed only to Head Security Officers; each incident report shall have its initial status set to Pending; only one officer can be assigned to a report at a time; an officer with an active assignment shall be considered unavailable for another active report; after a successful assignment the status shall automatically change to Assigned; the sequence of statuses is Pending → Assigned → Under Investigation → Resolved → Closed; the date and time of assignment are automatically recorded; all reassignment data are recorded in the assignment history; the assigned officer is notified every time he or she is assigned to a new report; reports with status Closed cannot be reassigned; all assignment data are logged in the audit log.

---

#### 3.1.4 Update / Close Report

**As a** Security Officer

**I want** to update the status and investigation details of an assigned incident report, review resolved reports, and close reports after the issue has been resolved

**So that** the progress of each incident can be tracked accurately, investigation findings are properly documented, and completed cases can be reviewed and closed appropriately.

**Acceptance Criteria**

**FR-4.1 — Updating an Assigned Report to "Under Investigation"**

**Given** an incident report has already been assigned to a Security Officer,

**When** the assigned Security Officer starts the investigation and updates the status to "Under Investigation",

**Then** the report status shall be updated to "Under Investigation", the date and time of the update shall be automatically recorded, and the updated status shall be available to authorized users.

**FR-4.2 — Resolving an Incident Report**

**Given** an incident report is currently "Under Investigation",

**When** the assigned Security Officer completes the investigation and updates the status to "Resolved" with investigation findings,

**Then** the investigation findings shall be saved, the report status shall be updated to "Resolved", and the date and time of resolution shall be automatically recorded.

**FR-4.3 — Investigation Findings Requirement**

**Given** an incident report is currently "Under Investigation",

**When** the assigned Security Officer attempts to mark the report as "Resolved" without providing investigation findings,

**Then** the system shall reject the update and display a warning indicating that investigation findings are required.

**FR-4.4 — Moving Resolved Reports to Completed**

**Given** an incident report has been marked as "Resolved",

**When** the Security Officer views their assigned reports,

**Then** the resolved report shall no longer appear in the active reports and shall be available in the completed reports.

**FR-4.5 — Head Security Officer Review of Resolved Reports**

**Given** an incident report has been marked as "Resolved",

**When** the Head Security Officer reviews the report,

**Then** the system shall display the investigation findings, assigned Security Officer, current status, relevant timestamps, assignment history, and status history before the report is closed.

**FR-4.6 — Closing a Resolved Report**

**Given** an incident report has been marked as "Resolved",

**When** the Head Security Officer chooses to close the report,

**Then** the report status shall be updated to "Closed", the closing date and time shall be automatically recorded, and a closure entry shall be added to the report history.

**FR-4.7 — Head Security Officer Closure Authorization**

**Given** an incident report is currently "Resolved",

**When** a user attempts to close the report,

**Then** only the Head Security Officer shall be authorized to close the report, while a non-head Security Officer shall be denied access.

**FR-4.8 — Preventing Invalid Status Transitions**

**Given** an incident report has a current status,

**When** a user attempts to change the status,

**Then** the system shall only allow the following status sequence:

`Pending → Assigned → Under Investigation → Resolved → Closed`

**And** any invalid status transition shall be rejected with an appropriate warning message.

**FR-4.9 — Closed Report Read-Only**

**Given** an incident report has been marked as "Closed",

**When** a user attempts to modify its assignment, status, or investigation details,

**Then** the system shall reject the modification and preserve the report as read-only.

**FR-4.10 — Reassignment Notification**

**Given** an incident report is already assigned to a Security Officer,

**When** the Head Security Officer reassigns the report to another Security Officer,

**Then** the report shall be removed from the previous officer's active reports, assigned to the new officer, and the reassignment shall be recorded in the assignment history.

**FR-4.11 — Security Officer Report Visibility**

**Given** a Security Officer is logged into the system,

**When** the officer views incident reports,

**Then** the officer shall only be able to view reports assigned to them, while reports assigned to other Security Officers shall remain inaccessible.

**FR-4.12 — Head Security Officer Report Visibility**

**Given** a Head Security Officer is logged into the system,

**When** the Head Security Officer views incident reports,

**Then** the Head Security Officer shall be able to view reports across all statuses and assignments.

**FR-4.13 — Status and Investigation History**

**Given** an authorized user views an incident report,

**When** the report review information is requested,

**Then** the system sh

**Business Rules:** The assigned Security Officer is allowed to update the investigation status and details of an incident report; only the Head Security Officer is allowed to close a report; report statuses shall follow the sequence Pending → Assigned → Under Investigation → Resolved → Closed; a report can be marked "Under Investigation" only if its current status is "Assigned"; a report can be marked "Resolved" only if its current status is "Under Investigation"; investigation findings are required for marking a report as "Resolved"; a report can be marked "Closed" only if its current status is "Resolved"; each status update automatically includes date and time tracking; closing a report automatically records the closing date and time; reports marked "Closed" become read-only and cannot be modified through normal Security Officer operations; when a report is reassigned, it is removed from the previous officer's active reports and assigned to the new Security Officer, with the reassignment recorded in the assignment history; Security Officers can only view reports assigned to them; Head Security Officers can view reports regardless of their assignment or current status; Resolved reports no longer appear in the Security Officer's active reports and are available as completed reports; the system maintains the available history of status updates, investigation findings, and assignments; invalid status transitions shall be rejected by the system.

---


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

#### Feature 7 — Restricted Visitor Management

**As a** Security Officer
**I want** to add an individual to the restricted visitor list along with the reason, restriction type, and validity period
**So that** unauthorized or banned individuals can be prevented from entering the university premises.

**Acceptance Criteria**

**FR-7.1 — Adding a New Restricted Visitor**
**Given** an individual has violated university regulations,
**When** I access the Restricted Visitor Management interface and provide their full name, National ID or Student ID, contact information, reason for restriction, restriction type (temporary or permanent), start date, end date (for temporary restrictions), and remarks,
**Then** the system shall store the restriction information, display a confirmation message, add the visitor to the restricted visitor list, and record the action in the audit log.

**FR-7.2 — Handling Temporary Restrictions**
**Given** the restriction is temporary,
**When** I specify a start date and an end date,
**Then** the system shall activate the restriction only within the defined period, and shall automatically remove the visitor's restricted status once the end date is reached during periodic validation.

**FR-7.3 — Blocking Restricted Visitors During Entry**
**Given** a visitor exists in the restricted visitor database,
**When** I attempt to register or check in the visitor,
**Then** the system shall prevent the entry process and display the visitor's information, the reason for restriction, the restriction duration, and the recommended action for the Gate Operator.

**FR-7.4 — Requesting Exceptional Entry Permission**
**Given** a restricted visitor requires entry,
**When** I select the exception request option and provide the purpose of the visit, date and time of entry, hosting authority, and supporting remarks,
**Then** the system shall notify the Security Officer and the Proctor for approval, mark the request status as Pending, give the Gate Operator a confirmation message, and store the request in the system.

**FR-7.5 — Approving or Rejecting Exception Requests**
**Given** a pending exception request exists,
**When** I review the request and approve or reject it,
**Then** the system shall allow entry only for the approved date and time on approval, or keep the visitor restricted and notify the Gate Operator on rejection.

**FR-7.6 — Maintaining Security Audit Logs**
**Given** any restriction-related action occurs,
**When** the action is completed,
**Then** the system shall record the responsible user, the action performed, the timestamp, and relevant visitor information, and shall allow an Admin to search and review all restriction-related activities.

**Business Rules:** All registrations shall be checked against the Restricted Visitor List before completion; visitors listed in the Restricted Visitor List shall not be allowed entry without Security Officer approval; every restriction-related action shall be recorded in the audit log.

---

#### Feature 8 — Vehicle Entry and Exit

**As a** Gate Operator
**I want** to register, verify, and manage vehicle entry and exit records within the university campus
**So that** vehicle movements can be monitored, unauthorized access can be prevented, and accurate security records can be maintained.

**Acceptance Criteria**

**FR-8.1 — Registering a Vehicle Entry**
**Given** a vehicle arrives at a university entry point,
**When** I access the Vehicle Entry and Exit interface and provide the vehicle registration number, vehicle type, owner/driver's name and contact information, visitor category, purpose of visit, host/destination, and expected exit time,
**Then** the system shall register the vehicle and create a new entry record.

**FR-8.2 — Handling Student, Faculty, and Staff Vehicles**
**Given** the vehicle belongs to a student, faculty member, or university staff,
**When** the vehicle registration number is verified,
**Then** the system shall allow entry according to the registered user information.

**FR-8.3 — Handling Visitor Vehicles**
**Given** a visitor arrives with a private vehicle,
**When** the visitor information and host details are provided,
**Then** the system shall record both the visitor and vehicle information before granting access.

**FR-8.4 — Handling Government and Official Vehicles**
**Given** a government official or an authorized organization enters the campus,
**When** the official vehicle details are verified,
**Then** the system shall provide priority handling and record the visit as an official entry.

**FR-8.5 — Handling Delivery and Service Vehicles**
**Given** a delivery person, contractor, or service provider enters the campus,
**When** the purpose of the visit and destination are confirmed,
**Then** the system shall issue temporary access and record the vehicle information for security purposes.

**FR-8.6 — Recording Vehicle Exit**
**Given** a vehicle is leaving the campus,
**When** I record the vehicle exit,
**Then** the system shall update the corresponding entry record with the exit date and time.

**FR-8.7 — Viewing Vehicle Movement History**
**Given** I have appropriate authorization,
**When** I access the vehicle management section,
**Then** I shall be able to search and review previous vehicle entry and exit records for security monitoring and auditing purposes.

**FR-8.8 — Handling Restricted or Blacklisted Vehicles**
**Given** a vehicle is listed in the restricted or blacklisted vehicle database,
**When** I attempt to register the vehicle for campus entry,
**Then** the system shall display a warning message, prevent the vehicle from entering, highlight the registration number as restricted, notify the Gate Operator of the restriction reason, alert the Security Officer of the attempted entry, and record the attempt in the audit log.

**FR-8.9 — Issuing a Temporary Vehicle Pass**
**Given** a visitor, contractor, or event participant requires short-term vehicle access,
**When** the Gate Operator verifies the necessary information,
**Then** the system shall issue a temporary vehicle pass with a specified validity period.

**FR-8.10 — Handling Emergency Vehicles**
**Given** an emergency vehicle such as an ambulance, fire service, or police vehicle arrives at the campus,
**When** the vehicle is identified as an authorized emergency service,
**Then** the system shall grant immediate entry and record the visit as an emergency vehicle movement.

**Business Rules:** Every vehicle entry and exit transaction is logged with a timestamp; blacklisted vehicles are blocked at entry and reported to the Security Officer; emergency vehicles receive immediate entry while still being recorded for audit purposes.

---

#### 3.1.9 Guard Scheduling

**As a** Security Officer  
**I want** the system to automatically generate and maintain daily guard duty assignments based on available personnel, checkpoints, and shifts  
**So that** campus security posts remain adequately staffed while minimizing manual scheduling effort.

**Acceptance Criteria**

**FR-9.1 — Automatic Daily Roster Generation**  
**Given** active guards and checkpoints exist in the system,  
**When** the daily roster generation process runs,  
**Then** the system shall automatically assign available guards to checkpoints across all configured shifts and make the generated roster available to the Security Officer.

**FR-9.2 — Handling Insufficient Guards**  
**Given** the system is generating the daily roster,  
**When** the number of available guards is insufficient to cover all checkpoint and shift combinations,  
**Then** the system shall assign guards where possible, mark uncovered assignments as **Unassigned**, and notify the Security Officer of the affected checkpoints and shifts.

**FR-9.3 — Guard Views Assigned Duty**  
**Given** the daily roster has been generated,  
**When** a Guard accesses the scheduling dashboard,  
**Then** the system shall display the guard's assigned checkpoint and shift for the day, or display **"No duty assigned for today"** if no assignment exists.

**FR-9.4 — Reassigning Duties After Guard Leave**  
**Given** a guard has been assigned to a shift,  
**When** the Security Officer marks the guard as **On Leave** for a specific date,  
**Then** the system shall remove the guard from the roster, attempt to assign an available replacement, and if no replacement is available, mark the assignment as **Unassigned** and notify the Security Officer.

**FR-9.5 — Manual Roster Override**  
**Given** an automatically generated roster exists,  
**When** the Security Officer manually changes a guard's checkpoint or shift assignment,  
**Then** the system shall update the roster and record the change, including the officer's identity, timestamp, and reason for the modification.

**FR-9.6 — Including Temporary Guards**  
**Given** temporary personnel are required for a specified period,  
**When** a temporary guard or Ansar member is added and assigned an active date range,  
**Then** the system shall include that individual in roster generation only during the specified active period.

**FR-9.7 — Expiring Temporary Assignments**  
**Given** a temporary guard's active period has ended,  
**When** future rosters are generated,  
**Then** the system shall exclude the temporary guard from all new assignments and notify the Security Officer that the temporary assignment has expired.

**FR-9.8 — Including Newly Added Checkpoints**  
**Given** a new checkpoint has been added to the system,  
**When** the next roster is generated,  
**Then** the system shall include the checkpoint in the scheduling process and attempt to assign a guard to it. If no guard is available, the assignment shall be marked **Unassigned** and the Security Officer shall be notified.

**FR-9.9 — Excluding Deactivated Guards**  
**Given** a guard account has been deactivated,  
**When** future rosters are generated,  
**Then** the system shall exclude the guard from all assignments and notify the Security Officer if the removal results in uncovered checkpoint or shift assignments.

**FR-9.10 — Viewing the Scheduling Exception Log**  
**Given** scheduling exceptions have occurred,  
**When** the Security Officer accesses the exception log,  
**Then** the system shall display a chronological record of leave actions, manual overrides, temporary personnel additions, and assignment changes, including the date, reason, and responsible officer.

**Business Rules:** Only active guards shall be eligible for automatic roster generation; deactivated guards and guards on approved leave shall not be assigned to any shift during their inactive period; temporary guards and Ansar members shall only be considered for scheduling within their configured active date range; each checkpoint and shift combination shall have at most one assigned guard unless multiple guards are explicitly configured for that checkpoint; every duty assignment shall be linked to a specific date, checkpoint, shift, and guard; manual roster changes performed by a Security Officer shall override automatically generated assignments and shall be recorded in the audit log with the responsible officer, timestamp, and reason; uncovered checkpoint and shift combinations shall be marked as **Unassigned** and shall generate a notification to the Security Officer; newly added checkpoints shall automatically participate in future roster generation; scheduling exception records, including leave requests, manual overrides, temporary personnel additions, assignment changes, and unassigned duties, shall be retained for auditing purposes.

---

#### 3.1.10 Guard Attendance

**As a** Security Officer  
**I want** the system to record and monitor guard attendance based on scheduled duty assignments  
**So that** guard presence, punctuality, and shift completion can be tracked accurately.

**Acceptance Criteria**

**FR-10.1 — Guard Successfully Checks In**  
**Given** a guard has a duty assignment for the current shift,  
**When** the guard checks in before or at the scheduled start time,  
**Then** the system shall record the check-in time and mark the attendance status as **Present**.

**FR-10.2 — Guard Checks In Late**  
**Given** a guard has a duty assignment for the current shift,  
**When** the guard checks in after the scheduled shift start time,  
**Then** the system shall record the check-in time and automatically mark the attendance status as **Late**.

**FR-10.3 — Guard Successfully Checks Out**  
**Given** a guard has already checked in for the current shift,  
**When** the guard checks out at the end of the shift,  
**Then** the system shall record the check-out time and update the attendance record accordingly.

**FR-10.4 — Preventing Check-Out Without Check-In**  
**Given** a guard has not checked in for the current shift,  
**When** the guard attempts to check out,  
**Then** the system shall reject the action and display an appropriate error message.

**FR-10.5 — Automatically Marking Absence**  
**Given** a guard is scheduled for a shift,  
**When** the shift ends without a check-in being recorded,  
**Then** the system shall automatically mark the guard's attendance status as **Absent**.

**FR-10.6 — Guard Views Attendance History**  
**Given** attendance records exist for the guard,  
**When** the guard accesses the attendance page,  
**Then** the system shall display the attendance history, including the duty date, checkpoint, shift, check-in time, check-out time, and attendance status.

**FR-10.7 — Viewing Daily Attendance Summary**  
**Given** attendance records have been generated for a specific date,  
**When** the Security Officer accesses the attendance dashboard,  
**Then** the system shall display all scheduled guards along with their assigned checkpoint, shift, check-in time, check-out time, and attendance status.

**FR-10.8 — Filtering Attendance Records**  
**Given** attendance records exist in the system,  
**When** the Security Officer applies filters such as date or checkpoint,  
**Then** the system shall display only the attendance records matching the selected criteria.

**FR-10.9 — Linking Attendance to Scheduled Assignments**  
**Given** a guard has been assigned to a checkpoint and shift,  
**When** attendance is recorded,  
**Then** the system shall link the attendance entry to the corresponding duty assignment for auditing and reporting purposes.

**Business Rules:** Attendance records shall only be created for guards with a scheduled duty assignment; a guard may check in and check out only once for each scheduled assignment; check-out shall not be permitted unless a valid check-in exists; attendance status shall be determined automatically based on the scheduled shift time (Present, Late, or Absent); if no check-in is recorded before the scheduled shift ends, the system shall automatically mark the guard as **Absent**; every attendance record shall be linked to its corresponding duty assignment, checkpoint, shift, and duty date; all attendance updates, including check-in, check-out, automatic absence marking, and any manual modifications by an authorized Security Officer, shall be recorded in the audit log; attendance records shall be retained for reporting, auditing, and performance evaluation purposes.

---

#### 3.1.11 User Login & Logout

**FR-11.1 User Login**

**As a** Registered User
**I want** to log in using my juniv email address and password
**So that** I can securely access the system according to my assigned role.

**Acceptance Criteria**

**Scenario: Invalid Login Credentials**
**Given** I enter an incorrect email address or password,
**When** I attempt to log in,
**Then** the system shall deny access and display a generic error message without indicating whether the email address or password is incorrect.

**Scenario: Inactive User Account**
**Given** my account has been deactivated,
**When** I attempt to log in,
**Then** the system shall deny access and display an appropriate message indicating that the account is inactive.

**FR-11.2 User Logout**

**As a** Logged-in User
**I want** to log out whenever I finish using the system
**So that** no one else can access my account from the same device.

**Acceptance Criteria**

**Scenario: Logging Out Successfully**
**Given** I am currently logged in,
**When** I click the Logout button,
**Then** the system shall immediately terminate my session and redirect me to the login page.

**Scenario: Access After Logout**
**Given** I have successfully logged out,
**When** I try to access a protected page using the previous session,
**Then** the system shall deny access and require me to log in again.

**FR-11.3 Automatic Session Expiration**

**As a** Logged-in User
**I want** my session to expire automatically after a period of inactivity
**So that** my account remains secure if I forget to log out.

**Acceptance Criteria**

**Scenario: Session Timeout**
**Given** I have been inactive for the configured timeout period,
**When** the inactivity limit is reached,
**Then** the system shall automatically log me out and redirect me to the login page.

**Scenario: Active Session**
**Given** I continue interacting with the system,
**When** I perform actions before the timeout period expires,
**Then** the system shall keep my session active without interruption.

**FR-11.4 Invalid Login Error Message**

**As a** User
**I want** to receive a clear error message when I enter incorrect login credentials
**So that** I know the login attempt was unsuccessful without exposing sensitive information.

**Acceptance Criteria**

**Scenario: Displaying an Error Message**
**Given** the login credentials are invalid,
**When** I submit the login form,
**Then** the system shall display a generic error message such as "Invalid email or password."

**Scenario: Protecting Sensitive Information**
**Given** the login attempt fails,
**When** the error message is displayed,
**Then** the system shall not reveal whether the email address or the password was incorrect.

**FR-11.5 Change Password**

**As a** User
**I want** to change my own password from my profile settings
**So that** I can keep my account secure without contacting the Admin.

**Acceptance Criteria**

**Scenario: Successful Password Change**
**Given** I am logged in,
**When** I enter my current password and a valid new password,
**Then** the system shall update my password successfully and display a confirmation message.

**Scenario: Incorrect Current Password**
**Given** I enter an incorrect current password,
**When** I submit the password change request,
**Then** the system shall reject the request and display an appropriate error message.

**Scenario: Password Validation**
**Given** the new password does not meet the minimum password requirements,
**When** I submit the password change request,
**Then** the system shall reject the password and display the corresponding validation message.

**Business Rules:** Authentication is session-based; users must be provisioned by the Admin; passwords are never stored or transmitted in plaintext.

---


#### 3.1.12 Role-Based Access Control & Admin User Management

**FR-12.1 Creating User Accounts**

**As an** Admin
**I want** to create user accounts and assign roles
**So that** authorized users can access the system with appropriate permissions.

**Acceptance Criteria**

**Scenario: Creating a New User**
**Given** I am logged in as an Admin,
**When** I provide the user's name, email, role, and initial password,
**Then** the system shall create the account successfully and make it available for login.

**Scenario: Duplicate Email**
**Given** the email address already exists,
**When** I attempt to create another account with the same email,
**Then** the system shall reject the request and display an appropriate validation message.

**FR-12.2 Managing User Roles**

**As an** Admin
**I want** to assign or update user roles
**So that** users receive permissions appropriate to their responsibilities.

**Acceptance Criteria**

**Scenario: Updating a User Role**
**Given** a user account exists,
**When** I change the user's assigned role,
**Then** the system shall save the new role and apply the updated permissions at the user's next login.

**FR-12.3 Deactivating User Accounts**

**As an** Admin
**I want** to deactivate user accounts
**So that** former or unauthorized users cannot access the system while preserving historical records.

**Acceptance Criteria**

**Scenario: Deactivating a User**
**Given** a user account is active,
**When** I deactivate the account,
**Then** the user shall no longer be able to log in, and all existing records associated with that account shall remain unchanged.

**FR-12.4 Enforcing Role-Based Access Control**

**As a** User
**I want** the system to allow access only to features permitted for my role
**So that** sensitive information and administrative functions remain protected.

**Acceptance Criteria**

**Scenario: Authorized Access**
**Given** my role has permission to access a feature,
**When** I open the feature,
**Then** the system shall allow access.

**Scenario: Unauthorized Access**
**Given** my role does not have permission to access a feature,
**When** I attempt to access it,
**Then** the system shall deny access and display an authorization error without exposing sensitive information.

**FR-12.5 Updating User Profile**

**As a** Registered User
**I want** to update my own profile information
**So that** my personal information remains accurate.

**Acceptance Criteria**

**Scenario: Updating Profile Information**
**Given** I am logged in,
**When** I update my name, phone number, or profile picture,
**Then** the system shall save the changes successfully and display the updated information.

**Scenario: Editing Another User's Profile**
**Given** I am not an Admin,
**When** I attempt to edit another user's profile,
**Then** the system shall deny the request and allow me to edit only my own profile.

**Business Rules:** Only users whose accounts are created by the Admin can log in; each user can only access the features allowed for their role.

---

### 3.2 Non-Functional Requirements

#### 3.2.1 Performance Requirements

1. **Response Time:** The system should respond to any user action within 2 seconds. Loading pages such as incident lists or guard rosters should take no more than 500 milliseconds with up to 100 concurrent users.
2. **Scalability:** If the number of users suddenly increases by 20% during busy periods, the system should continue to operate smoothly without slowing down.
3. **Analytics Loading:** The analytics dashboard should fully load within 5 seconds when viewing data for the current academic year.
4. **Report Generation:** When a user requests a PDF report, it should be ready to download within 30 seconds, even if it covers a full year of data.

#### 3.2.2 Safety Requirements

1. **User Data Protection:** The system must keep all user data — such as incident reports and complaints — safe and private so that no unauthorized person can access or misuse it.
2. **Transaction Integrity:** If the system crashes or loses connection while saving data, it should either save everything completely or save nothing at all, so that no data is left in a broken or incomplete state.
3. **Anonymous Complaint Protection:** If a student submits a complaint anonymously, the system must never reveal their identity to anyone — not even to Admins or Security Officers.

#### 3.2.3 Security Requirements

1. **User Authentication:** Every user must log in with their credentials before accessing the system. The system shall only allow users to access features that match their role and block everything else.
2. **Data Encryption:** All sensitive information sent between the user's device and the server must be encrypted so that no one can read it in transit.
3. **Password Protection:** Passwords must never be stored as plain text; they must always be stored in a secure hashed format so that even if the database is accessed, passwords cannot be read.
4. **Session Management:** If a user stays inactive for a certain period, their session should automatically expire and they should be logged out. Once logged out, the old session cannot be reused.
5. **Audit Logging:** Every important action in the system — such as logging in, changing a role, updating an incident status, or modifying the restricted-visitor list — must be recorded with the user's name and the time it happened.

#### 3.2.4 Software Quality Attributes

1. **Usability:** The system should be simple and easy to use. At least 90% of users should find it satisfying based on feedback surveys.
2. **Reliability:** The system should be available 99.9% of the time. If the connection drops, the system should attempt to reconnect automatically and inform the user of what is happening.
3. **Mobile Friendly:** The screens used by Guards and Gate Operators must work properly on mobile phones without needing to scroll sideways or zoom in.
4. **Easy to Learn:** A new user should be able to complete a basic task — such as submitting a report or logging a visitor — just by looking at the screen, without needing training.
5. **Consistent Design:** All pages across the system should look and behave consistently, so users do not feel confused when switching between sections.

#### 3.2.5 Maintainability Requirements

1. **Modular Structure:** Each part of the system should be built separately so that fixing or updating one part does not break the others.
2. **Shared Services Documentation:** Common features like login, notifications, and audit logging should be clearly documented before development so all team members build them the same way.
3. **Build Order:** Core shared features must be built and tested first, before other modules that depend on them are developed.
4. **Single Audit System:** There should be only one central logging system used by all modules; no module should create its own separate way of recording events.

#### 3.2.6 Business Rules

1. **Role-Based Access:** Only users whose accounts are created by the Admin can log in. Each user can only access the features allowed for their role.
2. **Incident Workflow:** Every incident must go through a fixed set of steps — Reported → Under Investigation → Resolved → Closed. No step can be skipped and no step can go backward.
3. **Guard Scheduling:** A guard cannot be assigned to two different locations at the same time. The system must automatically reject any schedule that causes such a conflict.
4. **Blacklist Warning:** If a visitor or vehicle on the restricted list tries to enter the campus, the system must immediately show a clear warning to the Gate Operator and record the attempt.
5. **Easy Configuration:** The Admin should be able to add new users, halls, cameras, locations, and incident categories from within the system without any need for code changes.
6. **Database Efficiency:** The system must use proper database indexing so that searches stay fast as data grows. Analytics queries must only look at the data within the date range selected by the user.
