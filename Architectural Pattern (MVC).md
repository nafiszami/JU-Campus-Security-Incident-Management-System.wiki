## Introduction

The **Model-View-Controller (MVC)** architectural pattern is one of the most widely used software architecture patterns for developing web applications. It separates an application into three interconnected components: **Model**, **View**, and **Controller**, allowing each component to focus on a specific responsibility.

Originally introduced by **Trygve Reenskaug** in 1979, MVC has become the foundation of many modern web frameworks. It promotes a clear separation of concerns, making applications easier to develop, maintain, test, and scale.

For the **JU Campus Security and Incident Management System**, MVC provides an organized structure that enables multiple team members to work on different modules simultaneously while maintaining clean and reusable code.

---

# Core Concept

MVC divides an application into three major components.

## Model

The **Model** represents the application's data and business logic. It is responsible for interacting with the database, validating data, and implementing the system's core functionality. The Model has no knowledge of how the data is presented to users.

Examples:

- User
- Incident Report
- Visitor
- Vehicle Entry
- Guard Schedule
- Attendance
- Restricted Visitor

---

## View

The **View** is the presentation layer of the application. It displays information to users and provides interfaces for interaction. The View receives data from the Controller and presents it without containing business logic.

Examples:

- Login Page
- Student Dashboard
- Security Officer Dashboard
- Visitor Registration Screen
- Incident Reporting Screen
- Vehicle Entry & Exit Screen
- Guard Attendance Screen
- Administrator Dashboard

---

## Controller

The **Controller** acts as the intermediary between the View and the Model. It receives user requests, validates input, invokes the appropriate Model operations, and returns the appropriate View.

Examples:

- Authentication Controller
- Incident Controller
- Visitor Controller
- Vehicle Controller
- Guard Controller
- User Controller

---

# MVC Architecture

```text
                User
                  │
                  ▼
         +----------------+
         |      View      |
         |    (React)     |
         +----------------+
                  │
          User Request
                  │
                  ▼
         +----------------+
         |   Controller   |
         |   (Express)    |
         +----------------+
                  │
        Business Logic
                  │
                  ▼
         +----------------+
         |     Model      |
         +----------------+
                  │
          Database Query
                  │
                  ▼
         +----------------+
         |     MySQL      |
         +----------------+
                  │
            Retrieved Data
                  ▲
                  │
         +----------------+
         |     Model      |
         +----------------+
                  ▲
                  │
         +----------------+
         |   Controller   |
         +----------------+
                  ▲
                  │
         +----------------+
         |      View      |
         +----------------+
                  ▲
                  │
                User
```

---

# Request Flow

The following steps illustrate how a request is processed using the MVC architecture.

1. The user interacts with the application through the View.
2. The View sends the user's request to the appropriate Controller.
3. The Controller validates the request and invokes the necessary Model.
4. The Model executes the required business logic and communicates with the MySQL database.
5. The database returns the requested data to the Model.
6. The Model sends the processed data back to the Controller.
7. The Controller selects the appropriate View.
8. The View presents the updated information to the user.

---

# Why MVC for Our Project

The JU Campus Security and Incident Management System contains multiple user roles and several independent functional modules. MVC provides a structured approach that improves development and maintenance.

Reasons for selecting MVC include:

- Clear separation between presentation, business logic, and data.
- Easier collaboration among front-end and back-end developers.
- Reusable business logic across multiple interfaces.
- Improved maintainability and scalability.
- Easier testing and debugging.
- Strong support from modern web development frameworks.

---

# Advantages

- Clear separation of concerns.
- Improves code readability and maintainability.
- Front-end and back-end development can proceed independently.
- One Model can serve multiple Views.
- Easier unit testing of business logic.
- Encourages modular development.
- Widely supported by modern frameworks.

---

# Disadvantages

- Introduces additional structure for very small applications.
- Controllers may become large if responsibilities are not properly organized.
- Requires discipline to maintain separation between components.
- May be unnecessarily complex for simple projects.

---

# When to Use MVC

MVC is suitable when:

- The application contains multiple user roles.
- Business logic needs to be reused across different interfaces.
- The project has moderate or high complexity.
- Multiple developers work simultaneously.
- Long-term maintenance and scalability are important.

Example applications include:

- Campus Management Systems
- Security Management Systems
- Hospital Management Systems
- E-commerce Platforms
- Learning Management Systems

---

# When Not to Use MVC

MVC may not be appropriate when:

- The application is very small.
- Business logic is minimal.
- The overhead of multiple layers outweighs the benefits.
- Specialized architectures such as CQRS or Event-Driven Architecture better satisfy the system requirements.

---

# MVC Components in Our Project

## Models

- User
- Incident Report
- Visitor
- Vehicle Entry
- Guard Schedule
- Attendance
- Restricted Visitor

---

## Views

- Login Page
- Student Dashboard
- Security Officer Dashboard
- Administrator Dashboard
- Visitor Registration Screen
- Incident Reporting Screen
- Vehicle Entry & Exit Screen
- Guard Attendance Screen

---

## Controllers

- AuthenticationController
- IncidentController
- VisitorController
- VehicleController
- GuardController
- UserController

---

# Example Workflow

### Incident Reporting

1. A student opens the Incident Reporting page.
2. The student submits the report using the incident report form.
3. The Incident Controller validates the submitted information.
4. The Incident Report Model stores the report in the MySQL database.
5. The Controller returns a confirmation response.
6. The Student Dashboard displays a success message.
7. Security Officers access the same Incident Report Model through a different dashboard to review, assign, and update the incident.

This demonstrates how different Views can interact with the same Model through different Controllers while maintaining a clear separation of responsibilities.

---

# Technology Mapping

| MVC Component | Technology |
|--------------|------------|
| View | React |
| Controller | Express.js |
| Model | Node.js Business Logic |
| Database | MySQL |

---

# Project Folder Structure

The project follows a **separated frontend/backend structure**, consistent with the React–Express–MySQL stack described above. The backend is organized strictly along MVC lines (models, controllers, routes), while the frontend is organized by feature so that each role's dashboards and screens stay easy to locate.

```text
csims/
│
├── backend/
│   ├── src/
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── IncidentReport.js
│   │   │   ├── Visitor.js
│   │   │   ├── VehicleEntry.js
│   │   │   ├── GuardSchedule.js
│   │   │   ├── Attendance.js
│   │   │   └── RestrictedVisitor.js
│   │   │
│   │   ├── controllers/
│   │   │   ├── authenticationController.js
│   │   │   ├── incidentController.js
│   │   │   ├── visitorController.js
│   │   │   ├── vehicleController.js
│   │   │   ├── guardController.js
│   │   │   └── userController.js
│   │   │
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── incidentRoutes.js
│   │   │   ├── visitorRoutes.js
│   │   │   ├── vehicleRoutes.js
│   │   │   ├── guardRoutes.js
│   │   │   └── userRoutes.js
│   │   │
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js        # session/token verification
│   │   │   ├── rbacMiddleware.js        # role-based access control
│   │   │   ├── validateRequest.js       # input validation
│   │   │   └── auditLogger.js           # writes to the audit log
│   │   │
│   │   ├── config/
│   │   │   ├── db.js                    # MySQL connection setup
│   │   │   └── env.js                   # environment variable loader
│   │   │
│   │   ├── utils/
│   │   │   ├── notificationService.js
│   │   │   └── passwordHelper.js
│   │   │
│   │   └── app.js                       # Express app initialization
│   │
│   ├── server.js                        # entry point, starts the server
│   ├── package.json
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/                  # shared UI: buttons, modals, status badges
│   │   │   ├── auth/
│   │   │   │   └── LoginPage.jsx
│   │   │   ├── incidents/
│   │   │   │   ├── SubmitReportForm.jsx
│   │   │   │   ├── ViewFilterReports.jsx
│   │   │   │   └── ReportDetail.jsx
│   │   │   ├── visitors/
│   │   │   │   ├── VisitorRegistrationScreen.jsx
│   │   │   │   └── RestrictedVisitorManagement.jsx
│   │   │   ├── vehicles/
│   │   │   │   └── VehicleEntryExitScreen.jsx
│   │   │   ├── campus/
│   │   │   │   └── CampusEntryExitScreen.jsx
│   │   │   ├── guards/
│   │   │   │   ├── GuardScheduleScreen.jsx
│   │   │   │   └── GuardAttendanceScreen.jsx
│   │   │   └── admin/
│   │   │       └── AdminUserManagement.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── StudentDashboard.jsx
│   │   │   ├── SecurityOfficerDashboard.jsx
│   │   │   ├── GateOperatorDashboard.jsx
│   │   │   ├── GuardDashboard.jsx
│   │   │   ├── ProctorDashboard.jsx
│   │   │   └── AdministratorDashboard.jsx
│   │   │
│   │   ├── services/
│   │   │   └── api.js                   # Axios/fetch calls to backend routes
│   │   │
│   │   ├── context/
│   │   │   └── AuthContext.jsx          # logged-in user + role state
│   │   │
│   │   ├── routes/
│   │   │   └── AppRoutes.jsx            # role-based route protection
│   │   │
│   │   ├── App.jsx
│   │   └── index.js
│   │
│   ├── public/
│   ├── package.json
│   └── .env
│
├── database/
│   ├── schema.sql                       # table definitions
│   ├── seed.sql                         # sample/test data
│   └── migrations/
│
├── docs/
│   ├── SRS.md
│   ├── ProjectFlowDiagram.md
│   └── DFD/
│
└── README.md
```

**Notes on the structure**

- `backend/src/models/` contains one file per Model described in Section "MVC Components in Our Project" — each file defines its schema/queries and validation logic, with no knowledge of how data is displayed.
- `backend/src/controllers/` mirrors the Controllers listed earlier; each controller only orchestrates a Model and returns data, keeping business logic out of the routes.
- `backend/src/routes/` maps HTTP endpoints to controller functions and is where RBAC/authentication middleware is attached per route.
- `frontend/src/pages/` holds one dashboard per role (Student, Security Officer, Gate Operator, Guard, Proctor, Administrator), while `frontend/src/components/` groups the reusable screens by feature area (incidents, visitors, vehicles, campus entry/exit, guards, admin) so a component can be reused across multiple dashboards, echoing the "one Model can serve multiple Views" advantage discussed above.
- `database/` keeps schema and migration files separate from application code, so the database structure can evolve independently of the backend logic.
- `docs/` is where the SRS, project flow diagram, and DFDs produced earlier in this project live alongside the codebase.

---

# Conclusion

The **Model-View-Controller (MVC)** architecture provides a clean, modular, and maintainable structure for developing the JU Campus Security and Incident Management System. By separating the presentation layer, business logic, and data management, MVC improves code organization, facilitates collaboration among team members, and supports future system scalability.

Considering the project's multiple user roles, independent functional modules, and the React–Express–MySQL technology stack, MVC is an appropriate architectural pattern that enables efficient development while maintaining high code quality.

---

# References

- Reenskaug, T. *Thing-Model-View-Editor (MVC)*
- MDN Web Docs – MVC Architecture
- Microsoft Learn – ASP.NET MVC Architecture
- EDUCBA – MVC Design Pattern
- Software Engineering Stack Exchange – MVC Discussions
- Airbnb JavaScript Style Guide