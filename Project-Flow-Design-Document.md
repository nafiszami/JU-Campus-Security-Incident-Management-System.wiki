# Welcome to the JU-Campus-Security-Incident-Management-System wiki!

## Project Title

**JU Campus Security and Incident Management System**

### Team Information

1. Abdur Rob Mridha - 347
2. Tamjidul Islam Mohim - 351
3. Qazi Ibnul Nafis - 365
4. Asha Akter - 380
5. Mymuna Islam - 381
6. Jannatul Ferdousi - 404

---

## Overview of the Project

### Project Description

The JU Campus Security and Incident Management System is a web-based application designed to improve campus safety by digitizing security operations within Jahangirnagar University. The system enables users to report incidents, manage visitors and vehicles, assign guard duties, monitor attendance, and maintain restricted visitor records.

The system supports multiple user roles, including Admin, Proctor, Security Officer, Guard, Gate Operator, and Student, ensuring secure and role-based access to system functionalities.

### Target Platform

- Web Application
- Desktop Browser Support
- Mobile Browser Support

### Visual Style

The system follows a modern and professional design that is easy to use for all users.The features are:

- Modern and professional interface
- Clean and consistent layout
- Role-based dashboards
- University-themed color palette
- Responsive dashboard layouts
- Simple and user-friendly navigation

### Audio Style

The system uses lightweight audio notifications only when necessary.

- Alert tone for high-priority (SOS) incident reports
- Warning sound for restricted visitor detection
- Silent operation for normal activities to maintain a professional environment

---

## Project Flow Screens and Flow

### Project Flow Diagram

![Project Flow Diagram](Resources/flow_diagramsvg.svg)

### Screen Flow

---

## User Interface

### User Login & Logout

![User Login and Logout Screen](Resources/Login.jpg)

### Role-Based Access Control & Admin User Management
![Role-Based Access Control & Admin User Management](Resources/Admin.jpg)

### Submit Reports

![Submit Reports Screen](<Resources/Submit%20Reports%20UI%20(%20Rough)%20.jpeg>)

### View & Filter Reports

![View & Filter Reports Screen](Resources/Reports%20Dashboard.jpeg)

### Assign Report

![Assign Report Screen](Resources/assign_report.jpg)

### Update / Close Report

![Update Close Report Screen](Resources/update_close_report.jpg)

### Register Visitor

![Basic Ui Register Visitor](Resources/Register_visitor.jpg)

### Campus Entry & Exit Management

![Basic Ui Entry Exit](Resources/entry_exit.jpg)

### Restricted Visitor Management

![Basic UI for Restricted Visitor management](Resources/restricted_visitor.jpeg)

### Vehicle Entry and Exit

![Basic UI for Vehicle Entry and Exit](Resources/vehicle_entry_exit.jpeg)

### Guard Scheduling

![Basic Ui for Guard Scheduling](Resources/guard_scheduling.jpeg)

### Guard Attendance

![Basic Ui for Guard Attendance](Resources/guard_attendance.jpeg)

---

## Usage

### User Login & Logout 

This feature manages secure user access to the JU Campus Security Incident Management System. All registered users, including Admin, Proctor, Security Officer, Patrol Guard, Gate Operator, Hall Provost, and Student, must log in using their university email address and password. After successful login, the system redirects users to their role-specific dashboard and allows access only to the features permitted for their role. Users can log out at any time, and inactive sessions are automatically expired for security. The system also provides secure error messages for invalid login attempts and allows logged-in users to change their passwords while enforcing password strength requirements.

### Role-Based Access Control & Admin User Management

This feature allows the Admin to manage user accounts and control system access based on user roles. The Admin can create new accounts, assign or update roles, and deactivate accounts when necessary without deleting any existing data. The system automatically checks user permissions whenever a page or feature is accessed, ensuring that users can only perform actions allowed for their assigned roles. In addition, all users can update their own profile information, while only the Admin can change user roles and email addresses. This feature helps maintain system security, proper access control, and efficient user management.

### Submit Reports

User (Student, Guard, or Security Officer) selects "Submit Report" and fills in the incident category, description, location, priority level, and optional evidence images; the system validates the required fields. If the category and description are provided and any attached evidence is within the allowed file size/type, a unique Report ID is generated, the report is stored with status "Submitted," a confirmation message is shown, and the assigned Proctor / Security Officer is notified; if a required field is missing, an error is shown and the report is not saved. Every report is linked to the submitting user's account, a category and description are mandatory, and reports marked "Emergency / High Priority" trigger an immediate alert notification in addition to the standard confirmation.

### View & Filter Reports

User opens the Reports page; the system first checks the user's role to determine visibility scope — Admin, Proctor, and Security Officer can view all submitted reports, while a Student or Guard can view only the reports they personally submitted. The user then applies one or more filters (status, priority, category, date range) and/or a keyword search; the system queries the matching records and displays them as a paginated, sortable list. If no reports match the applied filters, an empty-state illustration is shown instead of a list; otherwise, each result appears with its Report ID, status badge, priority indicator, and submission date. Only authorized roles can view another user's reports, filters can be combined, and results can be sorted by date or priority.

### Assign Report

### Update / Close Report

### Register Visitor

The Register Visitor feature allows the Gate Operator to register visitors and temporary pass holders before they are granted access to the campus. The operator selects the appropriate visitor category, enters the required visitor and host information, and completes biometric registration if applicable. The system validates the information, checks the Restricted Visitor List, and generates a unique Visitor ID or Temporary Pass upon successful registration. All registration activities are recorded with timestamps for future verification, auditing, and security purposes.

### Campus Entry & Exit Management

The Campus Entry & Exit Management feature enables the Gate Operator to securely record the entry and exit of university community members, registered visitors, and temporary pass holders. Individuals are verified using biometric authentication or their Visitor ID/Temporary Pass before access is granted. The system records the date, time, gate location, and operator information, updates the individual's campus status, and maintains a real-time record of who is currently inside the campus. It also prevents unauthorized, duplicate, or expired access attempts while maintaining a complete movement history for auditing and emergency response.

### Restricted Visitor Management

The **Restricted Visitor Management** feature enables the **Security Officer** to identify and manage individuals who are restricted from entering the campus. The system verifies visitors using their National ID or contact number and immediately displays a high-priority alert if a restricted visitor is detected. It shows the restriction reason, type, and validity period, recommends blocking entry, and allows the Gate Operator to submit an Exception Request when special permission is required. All activities, including requests and approval decisions, are recorded in the Audit Log for accountability.



### Vehicle Entry and Exit

The **Vehicle Entry and Exit** feature allows the **Gate Operator** to register, verify, and monitor vehicles entering or leaving the campus. The system records vehicle details, driver information, visitor category, purpose, and destination while checking for restricted or blacklisted vehicles. If a restricted vehicle is detected, entry is blocked, the **Security Officer** is notified, and the event is logged. The system also supports emergency vehicle entry, temporary vehicle passes, vehicle exit recording, and maintains a complete history of vehicle movements for security monitoring and auditing.

### Guard Scheduling

The Guard Scheduling feature enables the Security Officer to efficiently generate, manage, and monitor daily guard duty assignments across all university checkpoints. The system automatically creates duty rosters based on the availability of active guards, configured checkpoints, and assigned shifts, while also allowing manual adjustments when operational requirements change. Security Officers can manage guard leave, assign temporary guards or Ansar personnel, handle uncovered checkpoints, and maintain a complete scheduling history for accountability. All scheduling activities, including automatic assignments, manual overrides, leave-based reassignments, and temporary deployments, are recorded with timestamps to support auditing and operational transparency.

### Guard Attendance

The Guard Attendance feature enables the Security Officer to monitor and record guard attendance based on the scheduled duty roster. Guards check in at the beginning of their assigned shift and check out upon completion, allowing the system to automatically determine attendance status such as Present, Late, or Absent. The Security Officer can view real-time attendance summaries, filter attendance records by date, checkpoint, shift, or status, and review individual attendance details linked directly to the corresponding duty assignment. The system maintains a complete attendance history, providing accurate records for performance monitoring, reporting, auditing, and future workforce planning.

## Assets

The following assets will be required for the development of the JU Campus Security and Incident Management System.

### Images

The following image assets are required for the JU Campus Security and Incident Management System.

| Image Asset                   | Description                                                                                           |
| ----------------------------- | ----------------------------------------------------------------------------------------------------- |
| Jahangirnagar University Logo | Official university logo used throughout the application.                                             |
| Application Logo              | Official logo of the JU Campus Security and Incident Management System.                               |
| Login Page Background         | Background image displayed on the login page.                                                         |
| Dashboard Banner              | Banner image displayed on the main dashboard.                                                         |
| Default User Avatar           | Default profile image used when a user has not uploaded a profile picture.                            |
| User Profile Photos           | Profile images uploaded by users.                                                                     |
| Incident Evidence Images      | Images uploaded by users as supporting evidence for incident reports.                                 |
| Empty State Illustrations     | Illustrations displayed when no reports, visitors, guards, vehicles, or search results are available. |
| Favicon                       | Browser icon representing the application.                                                            |

### Icons

#### Status Badges

Submitted, Under Investigation, Revision Required, Resolved, Emergency / High Priority, Draft

#### Priority Indicators

High, Medium, Low

#### Buttons

Submit Report, Save Draft, Cancel, Approve, Reject, Export, Resubmit, Confirm

#### Form & Input Elements

Text Field, Text Area, Dropdown / Select, Date Picker, Time Picker, Checkbox, Radio Button, Toggle Switch, File Uploader

#### Navigation

Home, Menu / Hamburger, Back Arrow, Forward Arrow, Expand / Collapse, Breadcrumb Chevron, More Options (kebab/ellipsis)

#### Report-Specific

Report ID Tag, Attachment / Paperclip, Comment / Reviewer Note, Timeline / History, Duplicate Warning, Audit Log, Investigation Case File

#### Roles & Identity

Student, Gate Operator, Security Officer, Administrator, Avatar Placeholder, Badge / ID Card

#### Communication

Email, Message / Chat, Phone, Alert / Siren, Bell (Notification), Send

#### System & Feedback

Success / Checkmark, Error / Warning Triangle, Info, Loading / Spinner, Network Offline, Lock / Security, Unlock, Refresh / Sync

#### Data & Analytics

Bar Chart, Pie Chart, Trend / Line Graph, Export to PDF, Export to CSV, Sort Ascending/Descending

#### Miscellaneous

Map / Campus Location, Building, Gate / Barrier, ID Badge Scan, Flashlight, Shield / Security, Archive, Trash / Restore
