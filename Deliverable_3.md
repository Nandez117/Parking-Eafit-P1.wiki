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

> **"For the EAFIT community, a parking lot made for you: efficient, safe, and without driving in circles."**

This document is the official **Brand Manual** for the PARKING EAFIT system. It serves as the definitive guide for anyone creating graphic materials, interface elements, or communications related to this project. Every visual and editorial decision must align with the standards described here. The complete manual is available at: [Full Brand Manual on Canva](https://canva.link/5k45l9ulseeaye8)

---

## Table of Contents

1. [What is PARKING EAFIT?](#1-what-is-parking-eafit)
2. [Strategic Identity](#2-strategic-identity)
   - [Purpose](#21-purpose)
   - [Mission](#22-mission)
   - [Vision](#23-vision)
   - [Values](#24-values)
   - [Tone of Voice](#25-tone-of-voice)
3. [Logo & Visual Guidelines](#3-logo--visual-guidelines)
   - [Logo Composition](#31-logo-composition)
   - [Planimetry & Proportions](#32-planimetry--proportions)
   - [Clear Space](#33-clear-space)
   - [Rules of Use](#34-rules-of-use)
   - [Logo Versions](#35-logo-versions)
4. [Slogan](#4-slogan)
5. [Color Palette](#5-color-palette)
   - [Main Brand Colors](#51-main-brand-colors)
   - [Interface (UI) Colors](#52-interface-ui-colors)
   - [State / Semantic Colors](#53-state--semantic-colors)
6. [Typography](#6-typography)
7. [Brand Identity in Action — Product Interfaces](#7-brand-identity-in-action--product-interfaces)

---

## 1. What is PARKING EAFIT?

PARKING EAFIT is a **real-time web platform** designed for the EAFIT university community — students, employees, and security staff. Its core function is to provide instant, accurate information about the availability of parking spaces on campus, eliminating the frustration and time wasted driving around looking for a spot.

Unlike traditional parking management tools, PARKING EAFIT is:

- **Web-based** — no app installation required. It works directly from any browser.
- **Real-time** — information is always up to date.
- **Role-aware** — different views and controls for students, employees, and security personnel.
- **Institutionally integrated** — it operates within EAFIT's existing infrastructure to protect data and ensure security.

---

## 2. Strategic Identity

The strategic identity defines *why* the brand exists, *what* it does, *where* it's going, and *how* it communicates. All visual and editorial decisions derive from this foundation.

---

### 2.1 Purpose

> *More than just counting cars.*

The system exists to **eliminate the frustration and stress** of driving around campus looking for a parking space. Every minute spent searching for a spot is a minute taken away from studying, working, or resting. PARKING EAFIT gives that time back to the community.

This is not simply a technical solution — it is a commitment to the well-being of the people who live and work at EAFIT every day.

---

### 2.2 Mission

> *To provide the EAFIT community with a fast, real-time web platform.*

The mission of PARKING EAFIT is to make it easy for students, employees, and security staff to **find, manage, and control parking spaces** on campus. By doing so, it improves internal mobility, reduces traffic congestion, and optimizes the use of university resources.

Key outcomes the mission aims to achieve:

- Reduction in time spent searching for parking.
- Better distribution of vehicles across available spaces.
- Improved real-time visibility for security personnel.
- A seamless, zero-friction experience for the end user.

---

### 2.3 Vision

> *To become the leading system for smart and sustainable mobility inside the educational institution.*

Looking forward, PARKING EAFIT aims to **evolve beyond a simple availability tracker**. The long-term vision is to build an intelligent ecosystem that:

- **Predicts occupancy patterns** based on historical data and recurring schedules.
- **Manages the university's physical resources** more efficiently through data-driven decisions.
- **Scales sustainably** to support a growing campus community.

The vision is to transform how mobility is understood and managed in a university context — making EAFIT a model for smart campus infrastructure in Colombia and beyond.

---

### 2.4 Values

The following three values are non-negotiable. Every design decision, every feature, and every communication must reflect them:

| Value | What It Means in Practice |
| :--- | :--- |
| **Efficiency** | Information must be accurate and delivered in real-time. There is no room for delays or outdated data. If the system says a spot is available, it must be available. |
| **Accessibility** | The platform is designed for *everyone* in the EAFIT community — regardless of technical skill level. It must be intuitive, easy to use, and require no installation or prior training. The interface should be equally comfortable for a first-year student on their phone and a security guard working outside. |
| **Security** | User data is protected by leveraging EAFIT's institutional infrastructure. The system does not collect unnecessary data, and all information is handled with the trust the university community expects. |

---

### 2.5 Tone of Voice

PARKING EAFIT communicates in a way that is:

- **Direct** — no unnecessary filler. Get to the point immediately.
- **Conversational** — as if a helpful colleague is speaking, not a corporation.
- **Human** — empathetic to the user's situation. The tone acknowledges that finding parking can be stressful and responds with calm, clear guidance.

**Target audience for communication:**
- A student who is late for class and needs a spot in under 2 minutes.
- A security guard managing flow at an entrance, often working in the sun.
- An employee arriving at peak hours when the lot fills fast.

All three need clarity, speed, and reliability — in that order.

---

## 3. Logo & Visual Guidelines

The PARKING EAFIT logo is the primary visual identifier of the brand. It must always be used correctly to maintain a consistent and professional image across all touchpoints.

---

### 3.1 Logo Composition

The logo is made up of two key elements working together:

1. **A hierarchical text block** — the brand name structured in a typographic arrangement that creates visual order and brand recognition.
2. **An iconic element** — a graphic symbol that visually represents a vehicle in motion or within a space, reinforcing the concept of smart parking at a glance.

Together, these elements communicate the brand's purpose without needing any explanation.

<img width="301" height="185" alt="image" src="https://github.com/user-attachments/assets/9a1c0a6b-6acf-4bb4-a667-c1ec47356718" />
<img width="260" height="126" alt="image" src="https://github.com/user-attachments/assets/0465655b-3df1-4b44-8a87-c8c732f52caa" />

---

### 3.2 Planimetry & Proportions

The logo follows strict geometric rules to ensure consistency across all applications:

| Property | Value |
| :--- | :--- |
| **Inclination angle** | 15° — applied to the iconic element, giving the logo a sense of movement and dynamism. |
| **Total width of the main set** | 8.45X — where X is defined as the total height of the capital letter **P** in the logotype. |

These proportions must not be altered under any circumstances. Stretching, compressing, or rotating the logo beyond the defined angle breaks the brand's visual integrity.

<img width="429" height="224" alt="image" src="https://github.com/user-attachments/assets/adfad2bc-911b-46b7-8bb6-b569ee41e0db" />

---

### 3.3 Clear Space

Clear space is the minimum breathing room that must exist around the logo at all times. Nothing — no text, no image, no graphic element — may enter this protected zone.

- **The clear space unit is defined as "X"**, which equals the total height of the capital letter **P** in the logotype.
- On all four sides of the logo, a minimum margin of **1X** must be maintained.

This rule ensures the logo never feels crowded or visually cluttered, regardless of the context in which it appears.

<img width="429" height="224" alt="image" src="https://github.com/user-attachments/assets/7e19b4d3-f4d3-428f-b92e-f9aa82b1c5c2" />

---

### 3.4 Rules of Use

####  Allowed

- Using the original logo in its approved color versions (see Section 3.5 below).
- Applying the **positive version** (dark logo on light background).
- Applying the **negative version** (light logo on dark background).
- Scaling the logo proportionally (always maintain aspect ratio).

<img width="391" height="128" alt="image" src="https://github.com/user-attachments/assets/22ec9686-5f19-4669-ab82-9f110ae8f3e3" />

####  Not Allowed

- **Do not change the colors** of the logo to anything outside the approved palette.
- **Do not change the order of the words** in the text block.
- **Do not change the direction or angle** of the logo elements.
- **Do not add shadows, gradients, or effects** not included in the original file.
- **Do not place the logo on busy backgrounds** that reduce legibility.
- **Do not stretch or compress** the logo disproportionately.
- **Do not use low-resolution versions** of the logo in print or large-format materials.

<img width="416" height="101" alt="image" src="https://github.com/user-attachments/assets/3a46111d-39ef-43c8-9e6b-25131820b716" />

---

### 3.5 Logo Versions

The logo has multiple approved versions to ensure legibility across different contexts and backgrounds:

| Version | When to Use |
| :--- | :--- |
| **Primary (Positive)** | Default version. Dark logo on white or light-colored backgrounds. |
| **Negative (Reversed)** | White logo on dark or colored backgrounds (e.g., Corporate Blue `#0c1d49`). |

<img width="404" height="74" alt="image" src="https://github.com/user-attachments/assets/5d38b84c-3160-48ca-9494-bbca0cbebc5c" />

---

## 4. Slogan

The official slogan of PARKING EAFIT is:

> ## *"For the EAFIT community, a parking lot made for you: efficient, safe, and without driving in circles."*

This slogan captures the three pillars of the brand promise in a single sentence:

| Element | What It Communicates |
| :--- | :--- |
| *"For the EAFIT community"* | The system is exclusive and tailored — it was built specifically for EAFIT, not a generic product. |
| *"a parking lot made for you"* | It is user-centered. The design decisions always start with the person, not the technology. |
| *"efficient, safe"* | Direct reference to two of the brand's core values: Efficiency and Security. |
| *"without driving in circles"* | A human, relatable pain point. Everyone who has circled a parking lot knows this feeling. It grounds the slogan in real life. |

**Usage guidelines for the slogan:**

- The slogan may appear alongside the logo or independently in campaign materials.
- It must always be reproduced exactly as written — no abbreviations or paraphrasing.
- The preferred typographic treatment is *italic* to differentiate it from other brand text.
- It should never be used in a color that conflicts with the brand palette.

---

## 5. Color Palette

Color is one of the most immediate and powerful expressions of brand identity. The PARKING EAFIT palette is divided into three groups, each serving a specific function. Consistency in color usage is essential for a professional and recognizable visual identity.

---

### 5.1 Main Brand Colors

These three colors form the **core identity** of PARKING EAFIT. They appear in the logo, headers, primary UI elements, and official communications.

| Color Name | Hex Code | Role |
| :--- | :--- | :--- | :--- |
| **Corporate Blue** | `#0c1d49` | Primary brand color. Used for logos, headers, key UI elements, and any surface that must convey authority and trust. |
| **Black** | `#000000` |  Used for body text and strong typographic contrast. |
| **White** | `#FFFFFF` |  Used for backgrounds, negative space, and reversed logo applications. |

<img width="350" height="109" alt="image" src="https://github.com/user-attachments/assets/5e824ad2-2292-43e1-9c08-dae83346d8c7" />


**Why this combination?**

Corporate Blue conveys trust, technology, and institutional seriousness — values aligned with EAFIT's identity. Black and White provide the contrast and simplicity needed for a system that must be read quickly, under any lighting condition.

---

### 5.2 Interface (UI) Colors

These colors are used exclusively within the product's user interfaces — dashboards, maps, data tables, and navigation elements. They support readability, hierarchy, and accessibility in digital environments.

| Color Name   | Hex Code              | Role |
|--------------|----------------------|------|
| **Dark Blue** | `#0d1b3e`           | Used for sidebars, navigation bars, and dark UI surfaces. Very close to Corporate Blue but slightly adapted for digital rendering. |
| **Text Gray** | `#374151`           | Default color for body text. Softer than pure black, reducing eye strain during extended use. |
| **Light Gray** | `#f3f4f6`          | Used for background surfaces, card backgrounds, and alternate row colors in tables. |
| **Medium Gray** | `#64748b` / `#767676` | Used for secondary text, captions, labels, and disabled or inactive states. Both values meet accessibility contrast requirements. |

---

### 5.3 State / Semantic Colors

These colors carry specific **meaning** within the system. They are used to communicate the real-time status of parking spaces and to provide feedback to the user. Their meaning must remain consistent throughout the entire product — never repurpose a state color for decorative use.

| State                         | Color Name | Hex Code(s)            | Meaning |
|-------------------------------|------------|------------------------|---------|
| **Occupied / Danger**         | Red        | `#ef4444` / `#dc3545`  | A parking space is occupied, an action failed, or a critical alert requires attention. |
| **Available / Success**       | Green      | `#22c55e` / `#198754`  | A parking space is available, an action was completed successfully, or a confirmation is given. |
| **Warning / Maintenance**     | Amber      | `#f59e0b`              | A space is reserved, under maintenance, or requires attention without being a critical error. Also used for transitional states. |
| **Information / Primary Action** | Blue    | `#4b82dc` / `#6d63f2`  | Informational messages, interactive buttons, links, and primary call-to-action elements within the UI. |

---

## 6. Typography

PARKING EAFIT uses **sans-serif typefaces** across all digital interfaces and communications. Sans-serif fonts were chosen for their superior readability on screens, clean appearance, and modern feel — all consistent with the brand's values of efficiency and accessibility.

**General typographic principles:**

- **Bold / Heavy weight** — used for titles, section headers, key metrics, and any information the user needs to find immediately (e.g., available space count).
- **Regular weight** — used for body text, descriptions, labels, and secondary information.
- **No decorative or serif fonts** — these are not part of the PARKING EAFIT identity and should never appear in official materials.

**Typography :**

| Level              | Usage                                      | Font Family      | Weight              |
|--------------------|--------------------------------------------|------------------|---------------------|
| H1 — Page Title    | Main screen titles                         | Anton            | Bold (Condensed)    |
| H2 — Section Header| Dashboard sections, card headers           | Inter            | Bold                |
| H3 — Subsection    | Sub-categories, filter labels              | Inter            | Semi-Bold           |
| Body               | Descriptions, instructions, general text   | Lexend Deca      | Regular             |
| Caption / Label    | Data labels, timestamps, secondary info    | Times New Roman  | Regular / Italic    |

<img width="625" height="184" alt="image" src="https://github.com/user-attachments/assets/b4472d7f-0d3c-4e47-91c0-9146a3d32a2e" />

---

## 7. Brand Identity in Action — Product Interfaces

The following section presents the **main interfaces of the PARKING EAFIT product**, demonstrating how the brand identity elements — logo, color palette, typography, and tone — are applied consistently throughout the user experience.

Each screenshot evidences the integration of:

- The **Corporate Blue (`#0c1d49`)** as the dominant color in navigation and headers.
- **State colors** (red for occupied, green for available) applied to real-time parking space indicators.
- **Sans-serif typography** maintaining clear hierarchy across all text elements.
- **White and Light Gray** backgrounds providing clean, uncluttered reading surfaces.
- The **logo** appearing in its correct approved version in all relevant contexts.

---

> **<img width="955" height="443" alt="image" src="https://github.com/user-attachments/assets/61a450c3-8595-47d2-a0f1-fc4244d7d1a7" />**
> *(Show the main screen a student or employee sees when they open the platform. Highlight the logo placement, color usage, and real-time availability indicators.)*


---

> **<img width="413" height="440" alt="image" src="https://github.com/user-attachments/assets/c87357d9-0a50-4963-9f3e-ad2490a85172" />**
> *(Show the interactive map or grid where users can see which spaces are occupied (red) and which are available (green). This is the core feature of the product.)*

---

> <img width="539" height="440" alt="image" src="https://github.com/user-attachments/assets/447daa7f-3583-4141-be4d-a09c35a1c940" />
> *(Show the interface used by security guards or administrators to manage entries, exits, and space statuses. Demonstrate how the same brand colors and typography apply in a more data-heavy context.)*

---

> <img width="800" height="307" alt="image" src="https://github.com/user-attachments/assets/1fc3c337-5fcd-4cca-8121-54a096510134" />
> *(Show charts using brand colors—red for critical states, green for availability, and blue for primary data—ensuring clarity and consistency.)*

---

*End of Brand Manual — PARKING EAFIT*

---

>  **Full brand manual available at:** [https://canva.link/5k45l9ulseeaye8](https://canva.link/5k45l9ulseeaye8)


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

 ## User 1 

### Session Overview
User 1 participated in the usability test focusing primarily on the **student experience**, where the main goal is to quickly understand parking availability rather than manage detailed data.

### Task Performance

#### 1. Identify Parking Occupancy
- User 1 was able to quickly identify which parking lot was the most occupied.
- The homepage was perceived as **clear and intuitive**.
- However, there was initial confusion between:
  - "Current occupancy" vs. "Total number of spaces"
- Suggested adding a **recommendation feature** to guide users toward the best parking option.

#### 2. Modify a Cell (Enter License Plate)
- User 1 successfully changed the status of a parking space.
- The **visual feedback (red color for occupied)** was clear and effective.
- **Main friction:**
  - Entering the license plate manually felt unnecessary and time-consuming.
  - This step was perceived as not valuable since:
    - The main interest is knowing whether spaces are available.
- Suggested improvement:
  - Replace manual input with **automated sensors or real-time detection**.

#### 3. Generate Report & Analyze Charts
- Charts were perceived as visually appealing.
- The general idea of the reports was understood.
- However:
  - The report button was not immediately noticeable.
  - Additional time was required to explore the interface.

###  Key Feedback & Insights

#### UX & Navigation
- Navbar is **too small and not noticeable**.
- Suggested:
  - Make it larger
  - Add color
  - Keep it **sticky** while scrolling
- Difficulty identifying how to return to the home screen → needs a **clear back/home button**.

#### Features & Expectations
- There was an expectation that the app would **guarantee a parking spot**, which created confusion.
- Recommendation:
  - Clearly communicate that the app provides **real-time information**, not reservation.

#### Maps & Location
- Suggested adding a **satellite view** to better understand parking locations.
- Especially useful for users unfamiliar with the campus.

---

## 2: Feedback and Features by user 2

## User 2 

### Session Overview
User 2 interacted with the system from a **management and monitoring perspective**, focusing on operational tasks such as updating parking status and generating reports.

###  Task Performance

#### 1. Identify Parking Occupancy
- Occupancy levels were successfully identified.
- The interface was perceived as relatively easy to interpret.
- No major issues were observed in this task.

#### 2. Modify a Cell (Enter License Plate)
- The task was completed successfully.
- Positive aspects:
  - Fast interaction
  - Clear visual state change
- However:
  - The plate input process was perceived as slightly inefficient.
  - Suggested improving the **input modal design**.

#### 3. Generate Report & Analyze Charts
- This was the most problematic task:
  - Took **up to 1 minute 22 seconds** to find the report button.
- Once accessed:
  - Reports were considered **very complete and valuable**.
- A **critical issue** was encountered:
  - System error due to “token limit”
  - This was misinterpreted as an **AI/chat-related issue**

###  Key Feedback & Insights

#### UI & Discoverability
- Report functionality is **hard to find**.
- Suggested:
  - Add a **"Quick Report" button**
  - Make reporting features more visible

#### Charts & Data Visualization
- Several issues were identified:
  - **Missing axis labels** → unclear if time is in minutes or hours
  - **Confusing color usage**:
    - Red tones were misinterpreted as “cars leaving” instead of occupancy
    - Suggested avoiding green-yellow-orange gradients
- Suggested adding:
  - A **real-time refresh button**
  - A new chart showing **peak hours by time of day**

#### Functional Gaps
- Missing or broken features were identified:
  -  "Contact Support" button does not work
  -   No FAQ/help section available

#### Business Logic Concerns
- Suggested improvements:
  - Proper **license plate validation** (alphanumeric, uppercase)
  - Alerts for:
    - **Restricted plates (Pico y Placa)**
    - **Blocked entrances**
- A logic issue was identified:
  - Queue time estimation should not increase if the user is first in line

---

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

# 📌 6. API implementation

This section demonstrates the integration and functionality of the API within the system, including how data is retrieved, processed, and displayed in real time.

https://youtu.be/LxcffQ9nLN4
