# 📌 1. Diagrams
1.1
1.2
1.3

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

# 📌 Usability Test Plan: PARKING EAFIT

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
# 📌 Feedbacks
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
* Change shades of red, not green-yellow - orange.
* They got confused between Occupation and the total amount of spaces per parking lot.
* Login types: (Enter license plate) (Do not enter license plate).
* The amount of cars that enter and cars that leave matters.
* They really liked the graphs.
* Add another graph, Depends on the time of day.
* Support button missing, What does it do?
* Does it solve the real problem?
* How does the application...
* There will absolutely be full parking lots.
* Inform status.
* Sensor that updates directly.
* License plates in each space.
* A student doesn't care if they lose the "how".