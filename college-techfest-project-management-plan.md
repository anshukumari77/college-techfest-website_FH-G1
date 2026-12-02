# College TechFest Website

## Project Management Plan, Activity Planning, File Structure & Database Design

**Repository:** `college-techfest-website`\
**Project type:** Team-based college project\
**Suggested duration:** 8 weeks\
**Suggested team size:** 5--6 members\
**Suggested technology stack:** HTML, CSS, JavaScript, React (optional),
Node.js + Express, MySQL, Git/GitHub

------------------------------------------------------------------------

# 1. Project Overview

The **College TechFest Website** is a web application used to plan,
promote, and manage a college technical festival. Students can view
event details, browse competitions and workshops, register for events,
and receive important announcements. Organizers can manage events,
registrations, schedules, and participant information through an admin
area.

### Main objectives

1.  Provide one central website for all TechFest information.
2.  Display event descriptions, dates, venues, rules, and schedules.
3.  Allow students to register for individual events.
4.  Help organizers manage events and participant registrations.
5.  Reduce manual registration work and maintain organized records.
6.  Make the website responsive and easy to use on mobile and desktop.

### Users and roles

  -----------------------------------------------------------------------
  Role                                Main responsibilities
  ----------------------------------- -----------------------------------
  Visitor                             View fest details, events,
                                      schedule, FAQs and contact
                                      information

  Student/Participant                 Create an account, register for
                                      events and view registration status

  Organizer                           View participants and manage
                                      assigned event information

  Admin                               Manage users, events,
                                      registrations, announcements and
                                      website content
  -----------------------------------------------------------------------

### Project scope

**In scope** - Home page and TechFest information - Events listing and
event detail pages - Student sign-up and login - Event registration -
Registration confirmation/status - Schedule, FAQs and contact page -
Admin dashboard for event and registration management - Database,
testing and deployment

**Out of scope for the first version** - Online payment gateway -
QR-code-based entry scanning - Mobile application - Automated
certificate generation - Complex analytics and third-party integrations

These can be added in a future version.

------------------------------------------------------------------------

# 2. Project Life Cycle

  -----------------------------------------------------------------------
  Phase                   Activities              Output
  ----------------------- ----------------------- -----------------------
  1\. Initiation          Identify the problem,   Project charter
                          objectives,             
                          stakeholders and        
                          feasibility             

  2\. Planning            Define scope, tasks,    Project management plan
                          timeline, resources,    
                          risks and               
                          responsibilities        

  3\. Design              Prepare wireframes, UI  Design documents
                          design, database schema 
                          and architecture        

  4\. Development         Build frontend,         Working website
                          backend, database and   
                          admin features          

  5\. Testing             Perform functional,     Test report
                          integration, usability, 
                          security and responsive 
                          testing                 

  6\. Deployment          Configure hosting,      Live website
                          database and production 
                          environment             

  7\. Closure             Collect feedback, fix   Final report and
                          final issues and        handover
                          document the project    
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 3. Work Breakdown Structure (WBS)

The project is divided into manageable work packages.

``` text
1. College TechFest Website
   1.1 Project Initiation
       1.1.1 Identify problem and objectives
       1.1.2 Identify stakeholders
       1.1.3 Define project scope
       1.1.4 Prepare project charter

   1.2 Project Planning
       1.2.1 Create WBS
       1.2.2 Estimate effort and duration
       1.2.3 Prepare project schedule
       1.2.4 Assign team responsibilities
       1.2.5 Identify risks and resources

   1.3 Requirement Analysis
       1.3.1 Gather student requirements
       1.3.2 Gather organizer requirements
       1.3.3 Define functional requirements
       1.3.4 Define non-functional requirements
       1.3.5 Review and approve requirements

   1.4 System Design
       1.4.1 Create page wireframes
       1.4.2 Design website navigation
       1.4.3 Design database tables
       1.4.4 Design backend API structure
       1.4.5 Review design

   1.5 Development
       1.5.1 Set up GitHub repository
       1.5.2 Develop home and information pages
       1.5.3 Develop event listing and details
       1.5.4 Develop sign-up and login
       1.5.5 Develop event registration
       1.5.6 Develop admin dashboard
       1.5.7 Connect backend with MySQL
       1.5.8 Integrate frontend and backend

   1.6 Testing
       1.6.1 Unit testing
       1.6.2 API testing
       1.6.3 Integration testing
       1.6.4 Registration workflow testing
       1.6.5 Responsive and usability testing
       1.6.6 Bug fixing and regression testing

   1.7 Deployment
       1.7.1 Configure hosting
       1.7.2 Configure production database
       1.7.3 Deploy application
       1.7.4 Verify live website

   1.8 Closure
       1.8.1 Prepare user documentation
       1.8.2 Collect feedback
       1.8.3 Final presentation
       1.8.4 Project handover
```

------------------------------------------------------------------------

# 4. Activity Planning

An activity is a specific piece of work that must be completed to
deliver the project. The following plan includes duration, dependency
and responsible role.

**Assumption:** One working week has five working days. Durations are
estimates and can be adjusted by the team.

  -----------------------------------------------------------------------------------
  ID            Activity                    Duration Predecessor   Responsible role
  ------------- ------------------ ----------------- ------------- ------------------
  A             Project selection              1 day ---           Project Manager
                and objective                                      
                setting                                            

  B             Stakeholder                   2 days A             Project Manager
                identification and                                 
                scope                                              

  C             Requirement                   3 days B             Business Analyst
                collection and                                     
                analysis                                           

  D             WBS, effort and               2 days B             Project Manager
                schedule planning                                  

  E             UI wireframes and             3 days C             UI/UX Designer
                navigation design                                  

  F             Database and API              3 days C             Backend Developer
                design                                             

  G             Repository and                 1 day D             Technical Lead
                development                                        
                environment setup                                  

  H             Home page and                 4 days E, G          Frontend Developer
                information pages                                  

  I             Event listing and             4 days E, G          Frontend Developer
                event detail pages                                 

  J             User                          4 days F, G          Backend Developer
                authentication                                     

  K             Event registration            4 days F, J          Backend Developer
                module                                             

  L             Admin dashboard               5 days F, G          Full-stack
                                                                   Developer

  M             Frontend-backend              3 days H, I, J, K, L Development Team
                integration                                        

  N             Unit and API                  3 days J, K, L       QA Tester
                testing                                            

  O             Integration and               3 days M, N          QA Tester
                responsive testing                                 

  P             Bug fixing and                3 days O             Development Team
                regression testing                                 

  Q             Deployment and                2 days P             DevOps/Technical
                production                                         Lead
                verification                                       

  R             Documentation and             2 days Q             Whole Team
                final presentation                                 
  -----------------------------------------------------------------------------------

### Suggested 8-week schedule

  Week     Planned work
  -------- -----------------------------------------------------
  Week 1   A, B, C --- initiation and requirements
  Week 2   D, E, F, G --- planning and design
  Week 3   H, I --- website pages
  Week 4   J --- authentication and database connection
  Week 5   K, L --- registration and admin dashboard
  Week 6   M, N --- integration and initial testing
  Week 7   O, P --- complete testing and bug fixing
  Week 8   Q, R --- deployment, documentation and presentation

Some tasks can run in parallel when different team members are
available. The project manager should update the schedule when actual
progress differs from the estimate.

### Key milestones

  Milestone                                      Target
  ---------------------------------------------- ---------------
  M1: Project scope approved                     End of Week 1
  M2: Requirements and design approved           End of Week 2
  M3: Main website pages completed               End of Week 3
  M4: Authentication completed                   End of Week 4
  M5: Registration and admin modules completed   End of Week 5
  M6: Integration completed                      End of Week 6
  M7: Testing approved                           End of Week 7
  M8: Website deployed and project submitted     End of Week 8

------------------------------------------------------------------------

# 5. Activity Dependency and Network Diagram

The dependency flow is shown below. An arrow means that the next
activity depends on the previous activity.

``` text
Start
  |
  v
A: Project Selection
  |
  v
B: Scope and Stakeholders
  |----------------------|
  v                      v
C: Requirements       D: Schedule and WBS
  |                      |
  |----------|           v
  v          v        G: Repository Setup
E: UI Design  F: DB/API Design
  |          |           |
  |          |-----------|
  v                      v
H/I: Website Pages      J: Authentication
                           |
                           v
                       K: Registration
                           |
F + G ----------------> L: Admin Dashboard

H + I + J + K + L
          |
          v
M: Integration
          |
          v
N: Unit/API Testing (can start on completed modules)
          |
          v
O: System and Responsive Testing
          |
          v
P: Bug Fixing
          |
          v
Q: Deployment
          |
          v
R: Documentation and Presentation
          |
          v
         End
```

**Dependency note:** The diagram is a simplified planning view. In
actual execution, testing can begin module by module while development
continues. The project manager should track the exact predecessor
relationships in the activity table.

------------------------------------------------------------------------

# 6. Team Roles and Responsibilities (RACI)

R = Responsible (does the work), A = Accountable (owns the result), C =
Consulted, I = Informed.

  Task                   Project Manager   UI/UX   Frontend   Backend/DB   Tester
  ---------------------- ----------------- ------- ---------- ------------ --------
  Scope and schedule     A/R               I       I          C            I
  Requirement analysis   A                 C       C          C            C
  UI design              I                 A/R     C          I            C
  Frontend development   I                 C       A/R        C            I
  Backend and database   I                 I       C          A/R          C
  Integration            A                 I       R          R            C
  Testing                I                 C       C          C            A/R
  Deployment             A                 I       R          R            C
  Final documentation    A/R               C       C          C            C

For a smaller team, one person may handle more than one role.

------------------------------------------------------------------------

# 7. Functional and Non-Functional Requirements

### Functional requirements

1.  Visitors can view TechFest details and announcements.
2.  Visitors can browse all available events.
3.  Students can create an account and log in.
4.  Logged-in students can register for an event.
5.  The system prevents duplicate registration for the same event.
6.  Students can view their registrations.
7.  Admins can add, update and delete events.
8.  Admins can view and manage registrations.
9.  Admins can publish announcements and schedules.

### Non-functional requirements

-   **Usability:** Simple navigation and readable content.
-   **Performance:** Pages should load quickly under expected college
    traffic.
-   **Security:** Passwords must be hashed; protected routes must verify
    user roles.
-   **Reliability:** Registration data should be stored consistently.
-   **Availability:** Website should be accessible during the fest.
-   **Compatibility:** Support modern desktop and mobile browsers.
-   **Maintainability:** Use modular code and clear documentation.

------------------------------------------------------------------------

# 8. Suggested Repository File Structure

``` text
college-techfest-website/
│
├── README.md
├── .gitignore
├── .env.example
├── package.json
│
├── docs/
│   ├── project-charter.md
│   ├── project-management-plan.md
│   ├── requirements.md
│   ├── activity-plan.md
│   ├── risk-register.md
│   ├── test-plan.md
│   └── meeting-minutes/
│
├── frontend/
│   ├── public/
│   │   ├── images/
│   │   └── favicon.ico
│   └── src/
│       ├── assets/
│       ├── components/
│       │   ├── Navbar.jsx
│       │   ├── Footer.jsx
│       │   ├── EventCard.jsx
│       │   └── ProtectedRoute.jsx
│       ├── pages/
│       │   ├── Home.jsx
│       │   ├── Events.jsx
│       │   ├── EventDetails.jsx
│       │   ├── Login.jsx
│       │   ├── Register.jsx
│       │   ├── MyRegistrations.jsx
│       │   ├── Schedule.jsx
│       │   ├── FAQ.jsx
│       │   └── AdminDashboard.jsx
│       ├── services/
│       │   └── api.js
│       ├── App.jsx
│       └── main.jsx
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── eventController.js
│   │   │   └── registrationController.js
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js
│   │   │   └── errorHandler.js
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── eventRoutes.js
│   │   │   └── registrationRoutes.js
│   │   ├── app.js
│   │   └── server.js
│   └── package.json
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
└── tests/
    ├── frontend/
    ├── backend/
    └── test-cases.md
```

### Folder explanation

-   `docs/`: Project management documents, requirements, risks and test
    plans.
-   `frontend/`: Pages and reusable UI components visible to users.
-   `backend/`: APIs, authentication, business logic and database
    connection.
-   `database/`: SQL schema and sample data.
-   `tests/`: Test cases and automated tests.
-   `.env.example`: Names of required environment variables; never
    commit real passwords or secrets.

------------------------------------------------------------------------

# 9. Database Design

The suggested database is **MySQL**. The main tables are:

  Table            Purpose
  ---------------- ----------------------------------------------------------
  users            Stores student, organizer and admin accounts
  events           Stores event name, description, date, venue and capacity
  registrations    Connects students with events
  announcements    Stores fest announcements
  event_schedule   Stores event timing and schedule details

### Relationship overview

-   One user can have many registrations.
-   One event can have many registrations.
-   Each registration belongs to one user and one event.
-   One event can have multiple schedule entries.
-   Admin/organizer accounts are stored in the users table with a role.

### MySQL database code

Create a file named `database/schema.sql` and paste this code:

``` sql
CREATE DATABASE IF NOT EXISTS college_techfest;
USE college_techfest;

-- 1. Users table
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    role ENUM('student', 'organizer', 'admin') DEFAULT 'student',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. Events table
CREATE TABLE events (
    event_id INT AUTO_INCREMENT PRIMARY KEY,
    event_name VARCHAR(150) NOT NULL,
    description TEXT,
    category VARCHAR(80),
    event_date DATE NOT NULL,
    start_time TIME,
    end_time TIME,
    venue VARCHAR(150),
    max_participants INT,
    status ENUM('upcoming', 'open', 'closed', 'completed')
        DEFAULT 'upcoming',
    created_by INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_event_creator
        FOREIGN KEY (created_by) REFERENCES users(user_id)
        ON DELETE SET NULL
);

-- 3. Registrations table
CREATE TABLE registrations (
    registration_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    event_id INT NOT NULL,
    registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('registered', 'cancelled', 'attended')
        DEFAULT 'registered',
    UNIQUE KEY unique_user_event (user_id, event_id),
    CONSTRAINT fk_registration_user
        FOREIGN KEY (user_id) REFERENCES users(user_id)
        ON DELETE CASCADE,
    CONSTRAINT fk_registration_event
        FOREIGN KEY (event_id) REFERENCES events(event_id)
        ON DELETE CASCADE
);

-- 4. Announcements table
CREATE TABLE announcements (
    announcement_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    message TEXT NOT NULL,
    published_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by INT,
    CONSTRAINT fk_announcement_creator
        FOREIGN KEY (created_by) REFERENCES users(user_id)
        ON DELETE SET NULL
);

-- 5. Event schedule table
CREATE TABLE event_schedule (
    schedule_id INT AUTO_INCREMENT PRIMARY KEY,
    event_id INT NOT NULL,
    schedule_date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    activity_name VARCHAR(150) NOT NULL,
    venue VARCHAR(150),
    CONSTRAINT fk_schedule_event
        FOREIGN KEY (event_id) REFERENCES events(event_id)
        ON DELETE CASCADE
);

-- Helpful indexes
CREATE INDEX idx_events_date ON events(event_date);
CREATE INDEX idx_registrations_event ON registrations(event_id);
CREATE INDEX idx_registrations_user ON registrations(user_id);
```

### Sample data

Create `database/seed.sql`:

``` sql
USE college_techfest;

-- Demo users only. In a real application, create password hashes
-- using a secure password-hashing library in the backend.
INSERT INTO users (full_name, email, password_hash, phone, role)
VALUES
('Demo Student', 'student@example.com', 'REPLACE_WITH_HASH', '9876543210', 'student'),
('Fest Admin', 'admin@example.com', 'REPLACE_WITH_HASH', '9876543211', 'admin');

INSERT INTO events
(event_name, description, category, event_date, start_time, end_time,
 venue, max_participants, status, created_by)
VALUES
('Code Clash', 'Competitive programming contest', 'Coding',
 '2027-02-10', '10:00:00', '13:00:00', 'Computer Lab 1', 100, 'open', 2),
('Robo Race', 'Robotics racing competition', 'Robotics',
 '2027-02-10', '14:00:00', '17:00:00', 'Main Ground', 50, 'open', 2),
('Tech Quiz', 'Quiz on technology and innovation', 'Quiz',
 '2027-02-11', '11:00:00', '12:30:00', 'Seminar Hall', 80, 'open', 2);

INSERT INTO announcements (title, message, created_by)
VALUES
('Registrations Open', 'Registration for TechFest events is now open.', 2),
('Welcome', 'Welcome to our College TechFest!', 2);

INSERT INTO event_schedule
(event_id, schedule_date, start_time, end_time, activity_name, venue)
VALUES
(1, '2027-02-10', '10:00:00', '10:30:00', 'Reporting and verification', 'Computer Lab 1'),
(1, '2027-02-10', '10:30:00', '13:00:00', 'Coding contest', 'Computer Lab 1'),
(2, '2027-02-10', '14:00:00', '17:00:00', 'Robo Race rounds', 'Main Ground');
```

**Important security note:** The sample password values are
placeholders, not usable passwords. In the real application, hash
passwords with a library such as Argon2 or bcrypt in the backend. Never
store plain-text passwords or commit production credentials.

### Useful SQL queries

``` sql
-- Show all upcoming/open events
SELECT *
FROM events
WHERE status IN ('upcoming', 'open')
ORDER BY event_date, start_time;

-- Show registrations with student and event names
SELECT
    r.registration_id,
    u.full_name,
    u.email,
    e.event_name,
    r.registration_date,
    r.status
FROM registrations r
JOIN users u ON r.user_id = u.user_id
JOIN events e ON r.event_id = e.event_id;

-- Count registrations for each event
SELECT
    e.event_name,
    COUNT(r.registration_id) AS total_registrations
FROM events e
LEFT JOIN registrations r
    ON e.event_id = r.event_id
    AND r.status <> 'cancelled'
GROUP BY e.event_id, e.event_name;

-- Show all events registered by one student
SELECT e.event_name, e.event_date, e.venue, r.status
FROM registrations r
JOIN events e ON r.event_id = e.event_id
WHERE r.user_id = 1;

-- Update an event status
UPDATE events
SET status = 'closed'
WHERE event_id = 1;

-- Cancel a registration
UPDATE registrations
SET status = 'cancelled'
WHERE registration_id = 1;
```

### Registration capacity rule

The database's unique constraint prevents the same student from
registering twice for the same event. The backend must also check event
capacity before inserting a registration. Perform the capacity check and
insert in a database transaction to avoid overbooking when several
students register at the same time.

------------------------------------------------------------------------

# 10. API Planning

Suggested backend API endpoints:

  ----------------------------------------------------------------------------------
  Method            Endpoint                     Purpose           Access
  ----------------- ---------------------------- ----------------- -----------------
  POST              `/api/auth/register`         Create student    Public
                                                 account           

  POST              `/api/auth/login`            Log in            Public

  GET               `/api/events`                List events       Public

  GET               `/api/events/:id`            View event        Public
                                                 details           

  POST              `/api/registrations`         Register for an   Logged-in user
                                                 event             

  GET               `/api/registrations/my`      View own          Logged-in user
                                                 registrations     

  GET               `/api/admin/registrations`   View all          Admin/Organizer
                                                 registrations     

  POST              `/api/admin/events`          Add event         Admin/Organizer

  PUT               `/api/admin/events/:id`      Update event      Admin/Organizer

  DELETE            `/api/admin/events/:id`      Delete event      Admin

  POST              `/api/admin/announcements`   Publish           Admin/Organizer
                                                 announcement      
  ----------------------------------------------------------------------------------

All protected endpoints must validate the user's session/token and role
on the server. Do not rely only on hiding buttons in the frontend.

------------------------------------------------------------------------

# 11. Risk Management

  -----------------------------------------------------------------------
  Risk              Probability       Impact            Mitigation
  ----------------- ----------------- ----------------- -----------------
  Development delay Medium            High              Set weekly
                                                        targets and
                                                        monitor progress

  Team member       Medium            Medium            Share
  unavailable                                           documentation and
                                                        assign backup
                                                        owners

  Database          Medium            High              Test database
  connection                                            connection early
  failure                                               and keep backups

  Duplicate         Medium            Medium            Add unique
  registrations                                         database
                                                        constraint and
                                                        backend
                                                        validation

  Too many          Medium            High              Check capacity in
  registrations                                         a transaction and
                                                        load-test

  Security          Medium            High              Hash passwords,
  vulnerability                                         validate input
                                                        and protect admin
                                                        routes

  Website slow      Medium            High              Optimize images,
  during fest                                           test expected
                                                        traffic and
                                                        monitor hosting

  Last-minute       High              Medium            Use change
  requirement                                           approval and
  changes                                               protect the core
                                                        scope
  -----------------------------------------------------------------------

### Risk response strategy

-   Avoid: Change the plan to remove the risk.
-   Mitigate: Reduce its probability or impact.
-   Transfer: Move responsibility through a suitable service or
    agreement.
-   Accept: Monitor the risk and prepare a contingency plan.

------------------------------------------------------------------------

# 12. Resource and Effort Planning

  -----------------------------------------------------------------------
  Resource                            Requirement
  ----------------------------------- -----------------------------------
  Human resources                     Project manager, UI/UX designer,
                                      frontend developer,
                                      backend/database developer, tester

  Hardware                            Laptops/PCs and internet connection

  Software                            VS Code, Git, GitHub, MySQL,
                                      browser, Postman

  Project tracking                    GitHub Projects, Trello or a
                                      spreadsheet

  Design                              Figma or paper wireframes

  Hosting                             A suitable frontend/backend hosting
                                      provider and MySQL hosting
  -----------------------------------------------------------------------

**Illustrative effort estimate:** For a five-person student team, assume
around 5 hours per person per week for 8 weeks. Total planned effort is
approximately **200 person-hours**. This is a planning assumption, not a
measured result.

------------------------------------------------------------------------

# 13. Testing Plan

  -----------------------------------------------------------------------
  Test ID                 Test scenario           Expected result
  ----------------------- ----------------------- -----------------------
  TC01                    Open the home page      Page loads and
                                                  navigation works

  TC02                    Submit sign-up with     Account is created
                          valid details           

  TC03                    Sign up with an         Clear validation error
                          existing email          is shown

  TC04                    Log in with valid       User is authenticated
                          credentials             

  TC05                    Log in with incorrect   Login is rejected
                          password                safely

  TC06                    View event list         Available events are
                                                  displayed

  TC07                    Register for an open    Registration is saved
                          event                   

  TC08                    Register twice for the  Duplicate registration
                          same event              is rejected

  TC09                    Register after capacity Registration is
                          is full                 rejected

  TC10                    Open admin page as a    Access is denied
                          student                 

  TC11                    Admin adds an event     Event appears in event
                                                  list

  TC12                    Open website on mobile  Layout remains usable

  TC13                    Submit invalid form     Validation message is
                          data                    displayed
  -----------------------------------------------------------------------

Testing should include: - Unit testing: individual functions and
components. - Integration testing: frontend, API and database working
together. - System testing: complete registration and admin workflows. -
Usability testing: navigation and form clarity. - Security testing:
authentication, authorization and input validation. - Regression
testing: verify old features after bug fixes.

------------------------------------------------------------------------

# 14. Git and GitHub Team Workflow

Suggested branch structure:

``` text
main
 ├── develop
 │    ├── feature/home-page
 │    ├── feature/event-list
 │    ├── feature/authentication
 │    ├── feature/registration
 │    └── feature/admin-dashboard
```

Suggested workflow:

1.  Clone the repository.
2.  Create a feature branch for each task.
3.  Make small, meaningful commits.
4.  Push the branch to GitHub.
5.  Open a pull request to `develop`.
6.  Ask a teammate to review the code.
7.  Merge after review and basic tests.
8.  Merge the tested release into `main`.

Example commands:

``` bash
git clone https://github.com/YOUR-USERNAME/college-techfest-website.git
cd college-techfest-website

git checkout -b feature/home-page

git add .
git commit -m "Add TechFest home page"
git push -u origin feature/home-page
```

Replace `YOUR-USERNAME` with the actual GitHub username. Do not commit
`.env` files, passwords, API keys or database credentials.

------------------------------------------------------------------------

# 15. Project Monitoring and Control

The project manager should:

1.  Conduct a short team meeting every week.
2.  Compare planned tasks with completed tasks.
3.  Update the activity schedule and task owners.
4.  Track open bugs and risks.
5.  Review pull requests and milestone completion.
6.  Record important decisions in meeting minutes.
7.  Escalate delays that affect the critical project deadline.

Suggested task status values:

-   To Do
-   In Progress
-   In Review
-   Blocked
-   Done

Suggested project performance measures:

-   Percentage of tasks completed
-   Number of open and closed bugs
-   Number of overdue tasks
-   Milestones completed on time
-   Number of successful registrations during testing

------------------------------------------------------------------------

# 16. How to Run the Project (Suggested Setup)

The following is a suggested setup for a React + Node.js + MySQL
implementation. The repository may need adjustment depending on the
framework actually selected by the team.

### Step 1: Clone repository

``` bash
git clone https://github.com/YOUR-USERNAME/college-techfest-website.git
cd college-techfest-website
```

### Step 2: Create the database

Open MySQL Workbench or the MySQL command line and run:

``` sql
SOURCE /full/path/to/college-techfest-website/database/schema.sql;
SOURCE /full/path/to/college-techfest-website/database/seed.sql;
```

Use the correct absolute path for your computer.

### Step 3: Configure environment variables

Create a local `.env` file in the backend folder. Example:

``` env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_local_mysql_password
DB_NAME=college_techfest
JWT_SECRET=replace_with_a_long_random_secret
```

Keep `.env` private and add it to `.gitignore`.

### Step 4: Install dependencies and start backend

``` bash
cd backend
npm install
npm run dev
```

The backend `package.json` must define a `dev` script and required
dependencies.

### Step 5: Start frontend

Open another terminal:

``` bash
cd frontend
npm install
npm run dev
```

The frontend and backend need to be configured to use the correct local
API URL.

------------------------------------------------------------------------

# 17. Project Explanation for Viva / Presentation

### Short explanation

"Our project is a College TechFest Website developed as a team project
using project management principles. The main purpose is to make the
planning and management of a college technical festival easier. Students
can view technical events, check schedules, create accounts and register
online. Organizers can manage event details and view participant
registrations through an admin dashboard.

We divided the project into phases: initiation, planning, requirement
analysis, design, development, testing, deployment and closure. We
created a Work Breakdown Structure, activity schedule, task
dependencies, milestones, team responsibilities and risk register. The
proposed system uses a frontend for the user interface, a backend for
business logic and a MySQL database to store users, events,
registrations, announcements and schedules. We use GitHub for version
control and team collaboration."

### Why did you choose this project?

"We chose this project because college technical festivals involve many
events and participants. Managing registrations and event information
manually can be difficult. A website provides a centralized platform and
makes information easier to access."

### What is the role of project management in this project?

"Project management helps us divide the work into smaller tasks,
estimate time, assign responsibilities, manage risks, track progress and
complete the project within the planned schedule."

### What is WBS?

"WBS stands for Work Breakdown Structure. It divides a large project
into smaller and manageable tasks. In our project, tasks include
requirement analysis, UI design, database design, development, testing
and deployment."

### What is an activity dependency?

"An activity dependency describes which task must be completed before
another task can start. For example, database design should be completed
before implementing the registration module."

### What is a milestone?

"A milestone is an important checkpoint in the project. Examples are
requirements approval, development completion, testing approval and
final deployment."

### What is the critical path?

"The critical path is the longest sequence of dependent activities that
determines the minimum project completion time. A delay in a
critical-path activity can delay the whole project. The exact critical
path should be calculated from the final activity durations and
dependencies."

### Why use MySQL?

"MySQL is a relational database. It stores structured information in
tables and supports relationships using primary keys and foreign keys.
It is suitable for users, events and registrations."

### What are the main project risks?

"Some important risks are development delays, database errors, duplicate
registrations, security problems and high website traffic. We reduce
these risks through task tracking, database constraints, testing, secure
authentication and performance checks."

------------------------------------------------------------------------

# 18. Final Deliverables Checklist

-   [ ] Project charter and objectives
-   [ ] Scope and requirement document
-   [ ] Work Breakdown Structure
-   [ ] Activity list with durations and dependencies
-   [ ] Gantt chart or weekly schedule
-   [ ] Network diagram
-   [ ] Team responsibility/RACI matrix
-   [ ] Risk register
-   [ ] UI wireframes
-   [ ] Database ER diagram and SQL schema
-   [ ] Frontend and backend source code
-   [ ] Test cases and test report
-   [ ] Deployment link or local demo
-   [ ] Final project report and presentation

**Submission note:** This is a complete planning template and proposed
technical design. Update the team names, actual dates, technologies,
completed tasks, screenshots and deployment details to match what your
team has genuinely implemented. Do not claim a feature is completed
until it has been built and tested.
