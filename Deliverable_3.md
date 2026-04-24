# 📌 1. Diagrams
1.1 DEPLOYMENT DIAGRAM
<img width="3025" height="1130" alt="image" src="https://github.com/user-attachments/assets/3a444ede-112a-4818-a811-ba4092c0cfbb" />
https://mermaid.ai/d/e7ff0f44-c2a3-4bca-a602-50d479cd38ea

### Technical Specification

**Disclaimer:** *This architecture represents a rigorous technical baseline for the production environment. This is not a final product, and all components, technologies, and structural decisions outlined below are subject to change as the development and testing phases evolve.*

#### 1. Infrastructure and Deployment (AWS)

The system is architected to run on a professional cloud environment to ensure reliability:

* **Compute (EC2):** The core application resides in an **AWS EC2 t3.micro instance**. This virtual server runs **Ubuntu 22.04 LTS**, providing a stable and secure environment for the Django backend.
* **Web Server Layer:** We utilize **Gunicorn** as a high-performance WSGI server to interface between the web requests and the **Django 5.x** logic, ensuring efficient handling of concurrent sessions.
* **Storage (EBS):** The database and static files are stored on **Amazon EBS (Elastic Block Store)**. This provides persistent block-level storage, ensuring that data is not lost even if the EC2 instance is stopped or rebooted.
* **Security:** Communication is secured via **HTTPS (TCP port 443)** using **TLS 1.3** encryption. Authentication is delegated to the **EAFIT SSO API** via REST, ensuring that sensitive user credentials never touch our local storage.

#### 2. Relational Database Specification (Data Rigor)

To address the requirement for technical rigor, the database schema follows the **Third Normal Form (3NF)**, eliminating data redundancy and ensuring referential integrity.

**Entity-Relationship Logic:**

* **ParkingLot (1:N) Zone:** A parking lot is divided into multiple specific zones.
* **Zone (1:N) ParkingSpace:** Each zone manages multiple individual parking spaces.

**Technical Constraints:**

* **Primary Keys (PK):** All tables implement an `Auto-Incrementing Integer PK` for optimized indexing and row identification.
* **Foreign Keys (FK):** Strict referential integrity is enforced. For example, `ParkingSpace.zone_id` is a FK pointing to `Zone.id`. We implement `ON DELETE CASCADE` constraints to ensure that if a zone is removed, its associated spaces are correctly cleaned up.
* **Domain Integrity:** The `status` field in the `ParkingSpace` table is constrained to specific values (`Available`, `Occupied`, `Maintenance`), preventing invalid data states.
* **ACID Compliance:** By using **SQLite 3**, we ensure that all transactions (like marking a spot as occupied) are Atomic, Consistent, Isolated, and Durable, preventing data corruption during simultaneous updates.
---

### 1.2 COMPONENT DIAGRAM

<img width="1218" height="485" alt="image" src="https://github.com/user-attachments/assets/950b2a34-d192-46ee-80d1-726be69a006d" />

https://lucid.app/lucidchart/84f36525-f012-49ad-bc6f-b495726b45bc/edit?viewport_loc=-4768%2C-2604%2C4308%2C2044%2C0_0&invitationId=inv_7cc58445-e969-40cd-b7c3-1f6d34c4cc10
### 1. Component Diagram Description

The architecture diagram is divided into four main nodes or environments, which group the system components:

**User Device**
> It represents the user's environment (web browser or mobile app). Its goal is to show the direct interaction of the final user with the platform.
└── **Web Browser / Client App:** This is the starting point for the final user. It represents the browser or mobile app the person uses to interact with the parking system.

**Web Server**
> This is the server where all the logic of the web application runs. Its mission is to make sure the system works correctly. This node hosts the main components: Web UI, Auth Manager, and Parking Engine.
├── **Web UI** (`<<frontend>>`): This is the user interface. Its job is to show the information visually and receive the user's clicks and actions.
├── **Auth Manager** (`<<controller>>`): This component handles the user login and system security.
└── **Parking Engine** (`<<subsystem>>`): This is the main brain of the system. It handles all the rules and logic about parking availability and status.

**Database Server**
> Here, all the system information is stored and managed. This information is necessary to show the user the real-time status of the parking lots.
└── **Data Persistence** (`<<database>>`): This component is responsible for saving and loading all the system information (like parking history and real-time status).

**EAFIT Institutional Server**
> It represents the university's external system that contains the records of the academic community. Its goal is to validate the user authentication when they try to log into the website.
└── **EAFIT SSO** (`<<external system>>`): This is the university's Single Sign-On system. It is an external system that has the official records to check if a user belongs to the university community.

---

*Each of the mentioned components is a key and modular piece in the development. This modularity makes them independent and makes maintenance easier in case of errors. Also, the components are related to each other through interfaces (visually represented as connectors and sockets). These interfaces clearly show what service one component offers and what the other needs to work. Every connection is vital for the correct operation of the application.*

### 2. Relationships and Interfaces Description

* **`IDashboard`**: This connects the Web Browser with the Web UI. It allows the user's device to see and use the visual dashboard of the system.
* **`ILogin`**: This connects the Web UI with the Auth Manager. The user interface uses this connection to send login information and request user verification.
* **`IOperations`**: This connects the Web UI with the Parking Engine. Through this interface, the frontend asks for real-time parking information to show to the user.
* **`IData`**: This is a shared connection. Both the Auth Manager and the Parking Engine use it to connect with Data Persistence. It allows them to save or read information from the database.
* **`IValidation`**: This connects the Auth Manager with the EAFIT SSO. Our system uses this interface to ask the university's server if the student's or employee's login details are correct.


### 1.3

# 📌 2. Corporate Identity Manual - Parking EAFIT
[In the following link, you will find the complete manual](https://canva.link/5k45l9ulseeaye8)

This document summarizes in a practical way the main characteristics of the **PARKING EAFIT** brand. It serves as a guide for creating all graphic elements and applying the corporate identity correctly.

> **"For the EAFIT community, a parking lot made for you: efficient, safe, and without driving in circles."**

---

## Strategic Identity

| Element | Description |
| :--- | :--- |
| **Purpose** | More than just counting cars, the system exists to eliminate the frustration and stress of driving around looking for a space. It allows students and staff to spend their time on what really matters: their studies and their well-being. |
| **Mission** | To provide students, employees, and security staff at EAFIT with a fast, real-time web platform. This platform makes it easy to find, manage, and control parking spaces, improving internal mobility and reducing traffic on campus. |
| **Vision** | To become the leading system for smart and sustainable mobility inside the educational institution. We want to evolve into an ecosystem that predicts occupancy and manages the university's physical resources efficiently. |
| **Values** | **Efficiency:** Information must be accurate and in real-time.<br>**Accessibility:** We design for everyone. The system must be intuitive and easy to use without installing anything.<br>**Security:** We protect information using the institution's infrastructure. |
| **Tone of Voice** | Direct, conversational, and human. Communication without complex technical words, designed for both a student in a hurry and a security guard working under the sun. |

---

## Logo and Visual Guidelines

| Specification | Detail |
| :--- | :--- |
| **Composition** | The logo is composed of a hierarchical text block and an iconic element that represents a vehicle. This visually reinforces the concept of smart parking. |
| **Planimetry** | It has a 15° inclination angle. The total width of the main set is 8.45X. |
| **Clear Space** | Defined by the variable "X" (which is equal to the total height of the letter P). This ensures breathing space around the logo. |
| **Rules of Use** | **Allowed:** Use of the original logo, positive and negative versions.<br>**Not Allowed:** Do not change the color, do not change the order of the words, and do not change the direction of the logo. |

---

## Color System and Typography

| Category | Colors (Hex Code) |
| :--- | :--- |
| **Main Colors** | Corporate Blue (`#0c1d49`)<br>Black (`#000000`)<br>White (`#FFFFFF`) |
| **Interface Colors (UI)** | Dark Blue (`#0d1b3e`)<br>Text Gray (`#374151`)<br>Light Gray (`#f3f4f6`)<br>Medium Gray (`#64748b`, `#767676`) |
| **State Colors** | Occupied/Danger (`#ef4444`, `#dc3545`)<br>Available/Success (`#22c55e`, `#198754`)<br>Warning/Maintenance (`#f59e0b`)<br>Information/Primary (`#4b82dc`, `#6d63f2`) |
| **Typography** | Use of sans-serif font families to ensure readability on screens. Different weights (bold, regular) will be used to organize data and information. |

# 📌 3 Requirements

The file requirements found in the development branch have been updated to contain the new libraries necessary for the program to function correctly 

# 📌 4 Usability Test Plan: PARKING EAFIT

**System Name and Version**
PARKING EAFIT - Version: 1.6

### General Objective
Validate that a user, upon accessing the platform directly, can intuitively understand the main dashboard information and locate real-time parking space availability in less than 2 minutes, without requiring technical assistance.

### Features or Modules to Evaluate
1. **Monitoring Module:** Visualization of the main dashboard and real-time space availability.
2. **General Navigation Module:** Interaction with the dashboard's visual elements.

### Out of Scope Features
1. System administration panel. (User role differentiation)
2. "Forgot my password" or email recovery flow.
3. Account creation, registration, and login.

### Entry Criteria (Prerequisites)
- The web system must be deployed (locally) and free of code errors.
- Secure and stable network connection.
- The database must be initialized.
- Laptop with access to an updated web browser (Chrome, Firefox, Edge).
- Distraction-free testing environment.

### Exit Criteria (Completion Conditions)
- The user has interacted with the dashboard and responded to the requested task.
- The evaluator has recorded comprehension times and observations.

### User Profile to Evaluate
Students, professors, or administrative staff from EAFIT University who use a private vehicle (car) to commute to the university campus.

**Relevant User Characteristics:**
- **Age:** Between 16 and 40 years old.
- **Technological Experience Level:** Basic to Intermediate (frequent use of smartphones, social networks, and university platforms like Interactiva).
- **Prior Knowledge:** Knows how to use a mouse and keyboard.

### Success Metrics (Quantitative)
- **Reach:** 2 users successfully access the page and determine which zone has available parking spots without asking questions.
- **Comprehension Time:** Time measured from when the user sees the dashboard until they successfully identify availability. *Target goal: < 1 minute.*
- **Interpretation Errors:** Number of times the user misinterprets the information (e.g., confuses occupied spots with free spots).

### Usability Indicators (Qualitative)
- **Effectiveness:** Did the user manage to understand the parking information correctly?
- **Efficiency:** How quickly did they find the needed data?
- **Satisfaction:** How clear, readable, and visually pleasing did they find the data presentation?

### Scales or Instruments to Use
- **Non-participatory direct observation:** Taking physical notes on facial expressions, comments, and behavior.
- **Stopwatch:** To measure execution times.
- **Post-test questionnaire (1-5 Likert Scale):** The user will be asked: *"How easy was it to create your account? (1 = Very difficult, 5 = Very easy)"* and *"How attractive did you find the platform's design?"*.

### Test Procedure Description
1. **Introduction:** Welcome the user and explain the dynamics.
2. **Contextualization:** Provide a fictional scenario: *"You arrive at EAFIT in your car, open this web page, and need to quickly know which parking zone you should head to. Your mission is to tell me which parking lot has the most free spots right now."*
3. **Single Task Execution:** The user observes the dashboard and interacts with it to search for the availability information.
4. **Closure:** Stop the stopwatch as soon as the user gives their answer, conduct a short interview about what they thought of the interface, and administer the satisfaction survey.

### Evaluator's Role
- Act as a passive observer.
- Do not intervene, do not give hints on where to click, and do not guide the user.
- Can only speak to encourage the user to think out loud (e.g., *"What are you thinking right now?"* or *"Why did you hesitate on that button?"*).
- Will only intervene in case of a critical system error that completely blocks the test.

---

### Instructions for the User

> "Hello, thank you for helping us. Today we are going to test the design of a platform called PARKING EAFIT. I am going to ask you to look at the screen and find certain information about the parking lots. 
>
> I want to clarify something very important: **We are evaluating the system, not you.** Don't worry about making mistakes because there are no wrong answers. If you feel lost, the problem is with the design, not you. 
>
> I ask you to please think out loud, tell me everything you are reading, thinking, or if something seems confusing. Do you have any questions before we begin?"

---
# Feedbacks
## 1: Initial Observations and UI Notes by user 1

* License Plate Validation
* Accepts only letters.
* Accepts only numbers.
* The tokens ran out.
* The navbar always remains visible so that the user doesn't get lost.
* The Occupation analysis is very cool.
* Add Motor/Engine, Add zone.
* The "Contact support" button doesn't work.
* Colors
* Validation.
* Insert license plates.
* It took a little while, the home screen is easy to discover.
* Maybe add colors to the home
* The report worked.
* Clicked on contact, it didn't work.
* If everything is full, is there an estimated wait time for the Line? REVIEW THE LINE THING.
* What did they want to see? Wait time in the Centered Line.
* License Plate Validation.
* Registered license plate with "pico y placa" restriction, issue an alert to the guard.
* Warn that it is Blocked.

---

## 2: Feedback and Features by user 2

* Questions the change per zone graph.
* There is no update button.
* Update previously.
* Change shades of red, not green-yellow-orange.
* They got confused between Occupation and the total amount of spaces per parking lot.
* Login types: (Enter license plate) (Do not enter license plate).
* The amount of cars that enter and cars that leave matters.
* They really liked the graphs.
* Add another graph, Depends on the time of day.
* Support button missing, What does it do?
* There will absolutely be full parking lots.
* Inform status.
* Sensor that updates directly.
* License plates in each space.
* A student doesn't care if they lose the "how".

# 📌 5
### 5.1
### 5.2
### 5.3. Retrospective

Based on the feedback and observations gathered from user testing (User 1 and User 2), we have identified key areas of success, features to implement, and bottlenecks to resolve in our upcoming sprints.

**What should we continue to do (best practices)?**
* **Persistent Navigation:** Keep the navbar always visible. Users noted this was very helpful to prevent them from getting lost within the app.
* **Clear Data Visualizations:** Continue developing the graphs and the Occupation analysis feature. Both users explicitly mentioned they liked these features and found them "very cool."
* **Intuitive Home Screen:** Maintain the current ease of discovery on the home screen, as users adapted to it quickly.
* **Reliable Core Features:** Continue ensuring that main functionalities, like the reporting system, work flawlessly from the first click.

**What should we start doing (process improvements & action items)?**
* **Implement Strict Input Validation:** We need to overhaul the License Plate validation. Currently, it incorrectly accepts only letters or only numbers. We must also add alerts for "Pico y Placa" restrictions and blocked vehicles.
* **Fix Broken Components:** Immediately repair the "Contact Support" button, which was reported as non-functional by multiple users.
* **Enhance Data Clarity & UX:** Clarify the difference between "Current Occupation" and "Total Amount of Spaces" to prevent user confusion. Additionally, consider adding more colors to the home screen for better visual engagement.
* **Add Requested Analytics:** Develop a new graph that filters data depending on the time of day, and start tracking the flow of cars entering versus leaving.
* **Implement Wait Time Estimations:** Add a feature to calculate and display the estimated wait time in line when parking lots are completely full.
* **Improve Update Mechanisms:** Add a manual "Update" button for users, and begin researching/planning the integration of direct sensors for real-time status updates in each space.

**What should we stop doing (process problems and bottlenecks)?**
* **Stop deploying confusing color schemes:** We need to stop using the current green-yellow-orange gradient for capacity, as it confused users. We should switch to distinct shades of red or a more universally understood color logic.
* **Stop inadequate error handling (API Limits):** Stop allowing the app to fail silently when "tokens run out." We need to implement better token management or clear error messages for the user.
* **Stop deploying "Dead Ends":** We must stop pushing UI elements to production (like the Contact button) that do not have backend functionality attached yet, as it frustrates users testing the app.
* **Stop mixing login flows:** We need to stop confusing users with the login types and make the distinction clearer between entering with a license plate versus entering without one.