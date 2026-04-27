# 📌 1. Diagrams
1.1 DEPLOYMENT DIAGRAM
<img width="1203" height="476" alt="image" src="https://github.com/user-attachments/assets/f9eded6a-6d76-44b0-bdf4-8ef4d85020c1" />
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


### 1.3 DATA MODEL

<img width="651" height="477" alt="image" src="https://github.com/user-attachments/assets/8f030ae0-8ecd-4d24-83b0-3b83e598bd23" />

**Changes and Improvements for Sprint 3:**
To improve the technical rigor of our database model, we maintained the visual schema but explicitly defined the following strict constraints in our technical specification table below:
1. **Primary and Foreign Keys:** We explicitly detailed the `PK` (Primary Key - yellow key icons) and `FK` (Foreign Key - red diamond icons) relationships to show the exact dependencies between tables.
2. **Data Rules (Constraints):** We defined strict `NOT NULL` rules for all required fields in the specification to prevent errors and keep our data consistent. 
3. **Audit Table Rigor:** We specified that the `StatusUpdate` table acts as an immutable log to track exactly which `AdminUser` changes the status of a `ParkingSpace`.

| Entity | Description | Key Role | Technical Constraints & Relationships |
| :--- | :--- | :--- | :--- |
| **ParkingLot** | Main entity grouping the parking spaces (cells). | Primary entry point for occupancy queries via `idParkingLot`. | **PK:** `idParkingLot`. Fields (`name`, `location`, `total_spaces`) must be `NOT NULL`. Has a **1:N** relationship with `ParkingSpace`. |
| **ParkingSpace** | Weak entity dependent on a specific `ParkingLot`. | Stores real-time status for high-speed availability lookups. | **PK:** `idParkingSpace`. **FK:** `parkingLot_id`. Status is constrained to specific values (e.g., 0=Available, 1=Occupied) and `NOT NULL`. |
| **AdminUser** | Independent entity for logistics/security staff. | Manages sessions; uses `password` (hashed) for security. | **PK:** `idAdminUser`. The `username` field must be `UNIQUE` and `NOT NULL` to prevent login errors. |
| **StatusUpdate** | Transactional/Bridge entity for auditing. | Connects `ParkingSpace` and `AdminUser` to create an immutable operational log. | **PK:** `idStatusUpdate`. **FKs:** `space_id` and `admin_id`. Automatically records the timestamp (`updated_at`) for every change. |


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
# 📌 4 Usability & User Experience Acceptance Test
### 4.1 System Information
**Parking EAFIT - Version 1.6**

### 4.2 General Objective of the Test
* Validate that the administrator user, upon entering the platform directly, can intuitively interpret the information presented on the main panel (Dashboard).
* Verify that the user can identify real-time parking space availability in less than two minutes without requiring technical assistance.
* Verify that the user is capable of modifying the status of a parking cell in a specific parking lot.
* Evaluate the system's ability to generate a report for a specific parking lot correctly and comprehensibly.

### 4.3 Scope of Evaluation
**Out of Scope Functionalities:**
* System user panel (User role differentiation).
* "Forgot my password" flow or email recovery.
* Account creation, registration, and login.
* Contact Support module functionality.

**Functionalities / Modules to be Evaluated:**
* **Monitoring Module:** Advanced visualization of the main panel and detailed tracking of space availability.
* **General Navigation Module:** Interaction with visual dashboard elements that are not directly related to the evaluation tasks.
* **Report Generation Module:** Generation of reports by the administrator user for a specific parking lot or a general comparison of all of them.
* **Parking Management:** Functionality to modify and update the status of individual parking cells within specific lots.

### 4.4 Input and Output Criteria

**Entry Criteria:**
* The web system must be deployed locally and be free of code errors.
* A secure and stable network connection must exist.
* The database must be correctly initialized.
* A laptop with access to an updated web browser (Chrome, Firefox, or Edge) will be used.
* The testing environment must be free of distractions to ensure user concentration.

**Exit Criteria:**
* The user has attempted and/or completed the tasks defined in the test script.
* The evaluator has recorded times, errors, and observations during execution.
* The user has expressed a clear level of satisfaction through verbal and/or gestural comments.

### 4.5 User Profile Definition

**User Type to be Evaluated:** Students, professors, or administrative staff of EAFIT University who use a private vehicle (car) to commute to the university campus.

**Relevant User Characteristics:**
* **Age range:** Between 16 and 40 years old.
* **Technical skill level:** Basic to Intermediate (frequent use of smartphones, social networks, and university platforms like Interactiva).
* **Previous experience with similar systems:** Medium.
* **Context of use (mobile device, desktop, environment):** Primarily from laptops or mobile devices, in university environments with a stable internet connection.

### 4.6 Success Metrics 
* **Task Completion Rate (%):** At least two users manage to log into the platform and correctly determine the zone with available spaces without requiring technical assistance.
* **Time per Task (seconds/minutes):** Measured from the moment the user views the dashboard until they identify space availability. Target: Less than 2 minutes.
* **Error Rate:** Number of instances where the user misinterprets system information, such as confusing occupied spaces with available ones.
* **User Satisfaction Level:** Qualitative evaluation based on the user's verbal and gestural reactions during the test, complemented by a short post-test survey.

### 4.7 Usability Indicators

* **Learnability:** Determines how quickly the user becomes familiar with the interface and can perform tasks without assistance.
* **Effectiveness:** Evaluates whether the user correctly understands the parking space information and completes tasks without errors or confusion.
* **Efficiency:** Measures the speed with which the user finds the necessary information, such as space availability, minimizing time and required steps.
* **Error Prevention and Recovery:** Observes the system's ability to avoid interpretation errors and offer clear mechanisms to correct them when they occur.
* **Memorability:** Evaluates whether the user can easily remember how to perform the main tasks after a period without using the system.
* **Satisfaction:** Analyzes the user's perception regarding the clarity, readability, and visual appeal of the data presentation on the dashboard.

### 4.8 Scales and Instruments
To evaluate the system's usability, the following tools and instruments will be used to obtain a proper assessment, combining both quantitative and qualitative methods.

**Post-test Questionnaire (Likert Scale 1–5):** At the end of the test, a brief questionnaire will be administered to measure user satisfaction and perception regarding the system's ease of use and visual design.
*Examples of questions:*
* How attractive did you find the platform's design?
* How easy was it to understand the information presented on the dashboard?
* How intuitive did you find navigating the platform?
* How clear was it to identify available spaces on the map or list?
* How consistent was the use of colors, icons, and text to represent availability?

**Non-participatory Direct Observation:** The evaluator will take physical notes on facial expressions, comments, and user behavior during task execution, without intervening in the process.

**Chronometer:** Used to measure the execution times of each task, allowing for the calculation of efficiency and average comprehension time.

**Observation Checklist:** Used to record behaviors, errors, times, and reactions during the test, complementing the information obtained through direct observation and the questionnaire.

**General Aspects**
- [ ] The user understood the task without asking for clarifications.
- [ ] The user navigated the dashboard intuitively.
- [ ] The user correctly identified available spaces.
- [ ] The user made interpretation errors (specify which ones).
- [ ] The user managed to complete the task within the expected time (< 1 minute). (Applicable to all)

**Behavior and Attitude**
- [ ] Shows expressions of satisfaction or frustration.
- [ ] Makes spontaneous comments about the interface or design.
- [ ] Requests help or guidance during the test.
- [ ] Becomes distracted or loses focus on the task.

**Final Evaluation**
- [ ] Level of satisfaction expressed verbally or through gestures.
- [ ] Additional observations from the evaluator.

### 4.9 Test Procedure Description

The test procedure will be developed following the stages described below:

* **Introduction and User Orientation:**
The user is welcomed, and the purpose of the test and the general dynamics are briefly explained. It is clarified that the objective is to evaluate the ease of use and comprehension of the system, not the user.

* **Task Explanation:**
A fictional scenario is presented to guide the interaction:
*"You arrive at EAFIT in your car, you open this website, and you need to quickly know which parking zone you should head to. Your mission is to tell me which parking lot has the most free spots at this moment."*

* **User Task Execution:**
The user observes the dashboard and interacts with the platform to identify parking space availability. During this stage, the evaluator performs non-participatory direct observation and records behaviors, expressions, and execution times using a chronometer.

* **Observation and Data Collection:**
The results obtained are documented, including comprehension time, interpretation errors, and relevant observations regarding the user's interaction with the interface.

* **Closing and Post-test Evaluation:**
The chronometer is stopped once the user gives their answer. Subsequently, a brief interview regarding the general perception of the interface is conducted, and the satisfaction questionnaire (Likert Scale 1–5) is applied to evaluate the user experience.

### 4.10 Evaluator Role

The evaluator is responsible for ensuring the correct development of the test session and the objective collection of data. Their functions are detailed below:
* **Provide instructions:** Present the initial scenario to the user and briefly explain the test dynamics, ensuring they understand the purpose.
* **Observe user behavior:** This encompasses the reactions or comments made by the user while executing the test.
* **Encourage "Think Aloud":** If the user remains silent for a long period, the evaluator may intervene with neutral questions such as: “What are you thinking right now?” or “What do you expect to happen if you click there?”, to better understand the user's thought process.
* **Record evidence:** Take note of execution times, errors made, spontaneous comments, and the user's gestural or verbal reactions during the test.
* **Manage the closing:** Apply the data collection instruments (Likert questionnaire and open questions) once the interaction is over and thank the user for their participation.
* **Avoid influencing user decisions:** Avoid any type of influence or suggestion that could alter the user's decisions or modify their behavior during the test.

### 4.11 Instructions for the User

Before starting the test, the evaluator will give the following indications to the participant:
*"Hello, thank you for helping us with this evaluation. Today we are going to test the design of a platform called PARKING EAFIT. I want to clarify something very important before we start: we are evaluating the system, not you. Do not worry about making mistakes, because there are no incorrect answers in this test. If at any moment you feel lost or confused, the problem lies with the design, not you."*

*"I ask you to think out loud: comment on everything you are reading, thinking, or if something results confusing. This will help us better understand your experience."*

*"You will have three tasks that will be told to you as you finish each one."*

**Tasks:**
1. Find the parking lot with the most availability at the moment.
2. Change the status of a cell in parking lot X (Lots will be changed to test different areas).
3. Generate a report for a single parking lot.

*"Do you have any questions before we begin?"*

### 4.12 Test Execution Results (Minimum Two Users)
Profile descriptions were made based on what the user was going to reflect or simulate for the test. Feedback provided by users was also included.

#### Group 1: Luis Miguel and Felipe
**Profile Description:** Students from the EAFIT community aged between 18 and 22. They have a low level of familiarity with systems similar to PARKING EAFIT. Private vehicle drivers used for commuting to the University.

**Tasks Performed:**
1. Find the parking lot with the most availability at the moment.
2. Change the status of a parking cell.
3. Generate a report for a single parking lot.

**Metrics Collected:**
* **Execution Time:** 45.02 seconds to identify status (identification in Engineers); 27.03 seconds to modify status; 43.02 seconds to generate the report.
* **User Errors:** They exhausted the system tokens while trying to generate the report. They initially thought the interface was meant for interacting with an Artificial Intelligence.
* **Completion Rate:** 100% (Successfully changed status, evaluated metrics, and generated reports).
* **Usability Scores (Likert Scale 1-5):**
  **Average: 4.6 / 5**

| Criterion | Score |
| :--- | :---: |
| Attractiveness (General platform design) | 5 |
| Ease of Use (Dashboard comprehension) | 5 |
| Intuitiveness (Platform navigation) | 4 |
| Clarity (Identification of spaces in the list) | 5 |
| Consistency (Use of colors, icons, and texts) | 4 |

**Usability Questionnaire Responses:**
* **How attractive did you find the platform's design?** Very attractive. They mentioned the home page is "perfect" and described the platform overall as "very cool" (muy bacana).
* **How easy was it to understand the information presented on the dashboard?** Very easy. They liked the charts very much and were able to evaluate metrics without issues, noting that it has "many functionalities."
* **How intuitive did you find navigating the platform?** Mostly intuitive, but with opportunities for improvement. They suggested the navigation menu (navbar) should always remain visible (fixed) when scrolling so the user doesn't get lost.
* **How clear was it to identify available spaces on the map or list?** Very clear. They were able to quickly identify availability and proceeded to modify cells without hesitation.
* **How consistent was the use of colors, icons, and text to represent availability?** Consistent. They immediately noticed the visual changes when modifying a cell's status, though they suggested a clear differentiation (with icons or sections) for motorcycles.

**Observations and Difficulties Encountered:**
The home page seemed very easy and perfect. They tested validation by entering only numbers or only letters in the license plate field, and it worked. Therefore, they suggested adding a restriction to only accept real license plate formats.

#### Group 2: Nicolás and Tomás
**Profile Description:** Students from the EAFIT community aged between 18 and 22. They have a medium level of familiarity with systems similar to PARKING EAFIT. Passengers (co-pilots) of private vehicles used to commute to the university.

**Tasks Performed:**
1. Find the parking lot with the most availability at the moment.
2. Change the status of a parking cell.
3. Generate a report for a single parking lot.

**Metrics Collected:**
* **Execution Time:** 22.27 seconds to identify status (identification in Engineers); 19.05 seconds to modify status; 36.94 seconds to generate the report.
* **User Errors:** They attempted to use the "Contact Support" button, which was out of scope at the time of the test.
* **Completion Rate:** 100%. They successfully generated the report and completed all tasks.
* **Usability Scores (Likert Scale 1-5):**
  **Average: 4.0 / 5** (Qualitative perception of the report as "incredible" and "very complete").

| Criterion | Score |
| :--- | :---: |
| Attractiveness (General platform design) | 4 |
| Ease of Use (Dashboard comprehension) | 4 |
| Intuitiveness (Platform navigation) | 4 |
| Clarity (Identification of spaces in the list) | 5 |
| Consistency (Use of colors, icons, and texts) | 3 |

**Usability Questionnaire Responses:**
* **How attractive did you find the platform's design?** Attractive and functional. They rated the report view as "incredible" and "very complete," although they noted the visual part of the charts requires adjustments.
* **How easy was it to understand the information presented on the dashboard?** They had specific difficulties. They mentioned that the "latest change by zone" chart confused them regarding whether cars were occupying spaces or leaving.
* **How intuitive did you find navigating the platform?** Moderately intuitive. They quickly discovered the functions but noticed the lack of an "Update" button to refresh data without reloading, and pointed out the issue with the support button.
* **How clear was it to identify available spaces on the map or list?** Very clear. In just 22 seconds, they identified that the Engineers' parking lot was the fullest.
* **How consistent was the use of colors, icons, and text to represent availability?** Not very consistent in the statistics section. They strongly questioned the use of "shades of red" in the charts, suggesting more standard and intuitive colors (green, yellow, red) or adding descriptions.

**Observations and Difficulties Encountered:**
They identified a logical flaw in the "wait time" calculation, as the system does not account for whether the user is first in line when the lot is full. They suggested implementing alerts for "Pico y Placa" restrictions, adding warnings if an entrance is blocked, differentiating motorcycles in the Languages lot, changing the shades of red in charts, and adding a refresh button.

***

#### Group 3: Samuel and Julián
**Profile Description:** Students from the EAFIT community aged between 18 and 22. They have a low level of familiarity with systems similar to PARKING EAFIT. Private vehicle drivers.

**Tasks Performed:**
1. Find the parking lot with the most availability at the moment.
2. Change the status of a parking cell.
3. Generate a report for a single parking lot.

**Metrics Collected:**
* **Execution Time:** 55.17 seconds to identify status (they initially chose to see what each part of the card shown on the home panel corresponded to); 19.04 seconds to modify status; 58.87 seconds to generate the report.
* **User Errors:** None.
* **Completion Rate:** 100%.
* **Usability Scores (Likert Scale 1-5):**
  **Average: 3.8 / 5**

| Criterion | Score |
| :--- | :---: |
| Attractiveness (General platform design) | 5 |
| Ease of Use (Dashboard comprehension) | 4 |
| Intuitiveness (Platform navigation) | 3 |
| Clarity (Identification of spaces in the list) | 4 |
| Consistency (Use of colors, icons, and texts) | 3 |

**Usability Questionnaire Responses:**
* **How attractive did you find the platform's design?** Practical, but they felt the interaction design requires too many steps. They focused more on utility than aesthetics.
* **How easy was it to understand the information presented on the dashboard?** Easy, but they suggested that information would be more useful if a peak-hour chart were added to better understand the parking lot's state.
* **How intuitive did you find navigating the platform?** They felt there was friction. They mentioned that typing the license plate is an "extra step that wastes time," suggesting that navigation and interaction should be more automated (e.g., using sensors).
* **How clear was it to identify available spaces on the map or list?** Clear. They identified the number of available spots without issue (mentioning the Engineering parking lot).
* **How consistent was the use of colors, icons, and text to represent availability?** Consistent for the current view, but they questioned if the graphic interface truly solves the underlying problem or if it should focus on more direct alerts.

**Observations and Difficulties Encountered:**
They quickly identified availability in Engineering. They expressed that manual license plate entry is a time-consuming extra step and suggested using sensors instead. They questioned the real value of the app ("How does it ensure you have a spot?"), clarifying that the focus should strictly be on informing the status. They suggested adding a chart that varies by time of day.

***

#### Group 4: Samuel and Samuel
**Profile Description:** Students from the EAFIT community aged between 18 and 22. Low familiarity with the system. One driver and one non-driving visitor.

**Tasks Performed:**
1. Find the parking lot with the most availability at the moment.
2. Change the status of a parking cell.
3. Generate a report for a single parking lot.

**Metrics Collected:**
* **Execution Time:** 26.34 seconds to identify status; 33.11 seconds to modify status; 56.04 seconds to generate the report.
* **User Errors:** They got lost looking for how to generate the report and mentioned the process "is not intuitive."
* **Completion Rate:** 100%, though with significant delays in the last task.
* **Usability Scores (Likert Scale 1-5):**
  **Average: 3.0 / 5**

| Criterion | Score |
| :--- | :---: |
| Attractiveness (General platform design) | 3 |
| Ease of Use (Dashboard comprehension) | 2 |
| Intuitiveness (Platform navigation) | 3 |
| Clarity (Identification of spaces in the list) | 4 |
| Consistency (Use of colors, icons, and texts) | 3 |

**Usability Questionnaire Responses:**
* **How attractive did you find the platform's design?** They felt it lacks identity and visual aids. They suggested using "more EAFIT colors" and adding a satellite image for better orientation.
* **How easy was it to understand the information presented on the dashboard?** Not very easy. Although they liked the statistics, the chart axes were unlabeled, so they didn't know if the numbers represented minutes or hours.
* **How intuitive did you find navigating the platform?** Not very intuitive. They got lost looking for the reports button, indicated the navigation menu (navbar) was too small, and explicitly requested a back arrow to return to the home page.
* **How clear was it to identify available spaces on the map or list?** Clear regarding numbers (identified Engineering), but spatially confusing. They expressed that a user unfamiliar with the lots needs visual references (like a satellite map) to know where they are.
* **How consistent was the use of colors, icons, and text to represent availability?** Requires improvement. They mentioned the need to use "colors that differentiate" tasks better and to make navigation buttons much larger with background colors to stand out.

**Observations and Difficulties Encountered:**
The chart axes generated confusion as they didn't know if the times were in minutes or hours. Having trouble finding the reporting area, they suggested adding a specific and more visible button to download the PDF. They recommended adding a back arrow, using more representative colors, and placing a satellite image to guide users who do not frequent the university parking lots.

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/5e449087-205e-4c09-8978-5dfb5096db11" />


### 4.13 Results Analysis

**Comparative User Analysis**
In general, all four user groups (all students and/or drivers from the EAFIT community aged 18 to 22) successfully completed 100% of the assigned tasks. However, the perception of the platform varied significantly depending on their approach while interacting with the system. While Group 1 and Group 2 had a smoother experience and rated the system with high averages (4.6/5 and 4.0/5 respectively), Groups 3 and 4 (with averages of 3.8/5 and 3.0/5) were more critical regarding interaction friction (such as manual license plate entry) and the lack of visual and navigation aids.

**Common Usability Issues**
Based on observations, several friction patterns were identified in the interface:
* **General Navigation (Navbar):** Several users agreed that the navigation menu is too small and disappears when scrolling. Additionally, there was a lack of a clear button or arrow to return to the home page quickly.
* **Chart Visualization:** There was general confusion in interpreting statistical data. Users did not understand if the axes represented minutes or hours. Likewise, the "latest change by zone" chart generated visual confusion due to the use of red shades that are not intuitively associated with availability.
* **System Feedback:** Absence of an "Update" button to refresh data.

**Differences in Performance**
Execution time and the way tasks were approached revealed different mental models among users:
* **Availability Identification:** Group 2 was the fastest, identifying availability in "Ingeniería" in just 22.27 seconds. In contrast, Group 3 took 55.17 seconds because they spent initial time exploring and interpreting the meaning of each card on the home panel.
* **Report Generation:** While Group 1 and Group 2 managed to generate reports efficiently (43.02s and 36.94s), Group 4 had significant delays (56.04s) by getting lost looking for the button, labeling the process as "unintuitive."

**System Strengths**
* **Main Panel Clarity:** All users managed to correctly identify available spaces at first glance of the list/map without requiring assistance.
* **Success Rate:** The platform functionally meets its main objective, reflected in a 100% completion rate for all missions.
* **Report Quality:** Once the functionality was discovered, users highly valued the completeness of the reports, describing them as "incredible" and "very complete."

**Critical Pain Points**
* **Manual Data Entry:** Requiring the administrator user to manually type the license plate to change a cell's status was seen as a "time-wasting extra step." The value of this manual interaction was questioned, suggesting it should be automated through sensors at the parking entrance.
* **Technical Limits:** System token exhaustion (API) failure during Group 1's test.
    * *Clarification:* Group 1 eventually managed to view the report generated by the system, although there was a slight delay during the initial generation.
* **Lack of Spatial Context:** For users who are not frequent visitors to the parking lots, simply mentioning the zone (e.g., "Ingeniería" or "Idiomas") is insufficient. The lack of an interactive map or satellite image for spatial orientation was noted by these users.

---

### 4.14 Conclusions and Improvement Opportunities

**Usability Expectations Fulfillment**
The Parking EAFIT system partially meets usability expectations. From a functional perspective, the system is successful: the task completion rate was 100%, demonstrating that users can easily identify parking availability, modify cell status, and generate reports. The initial dashboard is clear and fulfills its primary goal of informing. However, from a User Experience (UX) perspective, the system presents areas for improvement. The lack of intuitiveness in statistical charts, menu dynamism, and the need for automatic PDF report generation decrease overall satisfaction, indicating the system requires interface refinement.

**Key Improvements Based on User Recommendations**
* **UI and Constant Navigation:** Redesign the main menu (navbar) to be responsive, larger, and fixed (sticky) on the screen. Incorporate a visible button for report generation and basic navigation controls (back-to-home arrow).
* **Data Visualization Clarity:** Restructure statistical charts by adding labels to axes (specifying if they are hours or minutes) and modifying the occupancy color palette (replacing multiple "shades of red" with a traffic-light system: green, yellow, red).

**Prioritized Recommendations for Future Iterations**

**Must Have:**
* Resolve API consumption limits (tokens) when generating reports.
* Repair the "Contact Support" button.
* Label all chart axes and correct the color scale representing occupancy.
* Fix the navigation menu (navbar) so it does not disappear when scrolling.

**Should Have:**
* Redesign the "Generate Report" button to be visible and intuitive.
* Implement automatic alerts (e.g., vehicles with "Pico y Placa" or blocked entrances).

**Could Have:**
* Integrate a satellite image or map of the EAFIT campus to locate parking lots.
* Add a new chart showing occupancy projections based on peak hours.
* Create a visually distinct zone specifically for motorcycles in mixed parking lots (such as "Idiomas").
* Correct the "wait time" logic so it does not penalize the first user in line.

**Won't Have:**
* Conversational AI modules will remain out of scope, as the focus must stay strictly on real-time monitoring and reporting.

# 📌 5 Project Management
### 5.1. Project Backlog and Issue Tracking
Each requirement identified during the usability tests has been documented as a functional User Story, including its respective acceptance criteria, Gherkin scenarios, and priority.
To provide full visibility into the current progress of **Parking EAFIT**, we have enabled a public link where all active tasks, those in progress, and the technical debt for future iterations can be audited in real-time.
* **Project Backlog Link:** https://github.com/users/Nandez117/projects/3/views/1
> **Note:** The screenshots provided in this document reflect the state of the repository as of the latest Sprint review. For the most up-to-date task distribution and technical discussions, please refer to the live link provided above.

<img width="1356" height="815" alt="image" src="https://github.com/user-attachments/assets/42a62fe9-b346-4a18-8813-0072698d5695" />

### 5.2 Weekly Meetings (Agile Ceremonies)
In this section, we document our agile ceremonies to track the Sprint. To keep detailed control and meet the delivery requirements, we divided our record into two parts:

1. General Record (Excel): We document the group meetings, attendance, key milestones, and general team planning.
* https://eafit-my.sharepoint.com/:x:/g/personal/iocampos1_eafit_edu_co/IQDOBbCrW3gCRoMfEtMsT5EYAYS5_7WXaLQmokNyXSdvklo?e=ONxiE7

2. Individual Tracking (Google Forms): We implemented a method for individual reports. Using a form, each team member reports their specific work every week by answering the key questions of the agile methodology.
* Link: https://docs.google.com/forms/d/e/1FAIpQLSdQx44ukiSuushv-XvOhvdhrNc6VQUBqKy-tS4T9lb_IT9MAw/viewform
* Excel: https://docs.google.com/spreadsheets/d/1NhtxMmWTjx14tjRPRYg6NSXTGcEtpwG7z0YfmnWqjuI/edit?usp=sharing

<img width="775" height="421" alt="image" src="https://github.com/user-attachments/assets/8a248137-713e-4e4b-8360-232a85194598" />

<img width="525" height="611" alt="image" src="https://github.com/user-attachments/assets/6d40434b-5637-4a58-a786-07eafb0892f9" />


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

# 📌 6. Sprint Review & Demo

This section demonstrates the integration and functionality of the API within the system, including how data is retrieved, processed, and displayed in real time.

https://youtu.be/LxcffQ9nLN4
