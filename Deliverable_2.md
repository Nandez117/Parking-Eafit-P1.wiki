## 📌 ARQUITECTURE & DATA

### 1.1 DEPLOYMENT DIAGRAM

<img width="826" height="621" alt="image" src="https://github.com/user-attachments/assets/08b9402e-0853-4c3a-9028-8cbf1c4937cf" />

https://mermaid.ai/d/dd66bef4-bd65-456d-aa0a-9e64dfeaffe2

The deployment architecture for the **Parking EAFIT P1** system follows a client-server web model designed for simplicity, rapid development, and high accessibility. The diagram illustrates the following key nodes and technology choices:

* **Client Nodes (Student & Admin Devices):** Both the Student UI and the Admin Dashboard are accessed via standard web browsers (Chrome, Firefox, Safari). The frontend is built using **Bootstrap v5.3** and vanilla **JavaScript**, ensuring a lightweight, responsive design that adapts seamlessly to both smartphones and tablets without requiring native app installations.
* **Web Application Server:** The core logic is hosted on an **Ubuntu 22.04 LTS** server environment. It uses **Gunicorn 21.x** as the WSGI HTTP server to communicate with the **Django Framework v5.x** (running on **Python 3.11**). Django was selected for its robust Model-View-Template (MVT) architecture and built-in security features.
* **Database (Local File System):** For data persistence, we are utilizing **SQLite 3.43**. Unlike traditional standalone database servers, SQLite operates as a local file (`db.sqlite3`) within the server's file system. This approach significantly reduces infrastructure complexity and costs, which is ideal for the current scope of this academic project while maintaining full SQL relational capabilities through the Django ORM.
* **External System (EAFIT SSO):** To streamline access and enhance security, the system integrates via HTTPS with the **EAFIT Institutional Directory (SSO)**. This prevents the need for a separate authentication database, allowing users to securely log in using their existing university credentials.

All communications between the clients, the application server, and the external SSO are secured using standard **HTTPS (TCP port 443)** protocols to protect user data and session integrity.

**Disclaimer:** Please note that this architecture represents an initial design proposal for our academic project. This is not a final product, and all components, technologies, and structural decisions outlined below are subject to change in every aspect as the development and testing phases evolve.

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
<img width="844" height="603" alt="Modelorelacional_parkinEafit" src="https://github.com/user-attachments/assets/d82ce919-9534-49c9-b0b5-b4dae85ae194" />

# Technical Specification: Parking Monitoring System

## 1. Problem Description
Currently, the management and monitoring of space availability across various parking zones requires centralized control. A technological solution is needed to record the physical structure of campus parking lots, categorized by zones or blocks. 

The system must store:
* **Parking Lot Identity:** Name, location, and total capacity.
* **Real-time Monitoring:** The status of each individual space (**Occupied**, **Available**, or **Under Maintenance**).
* **Tracking:** Space number, current status, and the timestamp of the last update.

### Core Logic
- A **Parking Lot** contains many spaces.
- A specific **Parking Space** belongs to exactly one parking lot.
- A space receives multiple status updates over time.
- An **Administrator** can perform multiple updates.
---

## 2. Security & Auditing
For security and internal control, the system is restricted to **authorized administrative users** via credentials. 

**Business Critical Requirement:** The system must maintain an immutable **historical audit log** for every status change, documenting:
1. The administrator responsible for the change.
2. The exact timestamp.
3. The state transition (from state A to state B).
4. The specific space affected.

---

## 3. Data Model & Entities

| Entity | Description | Key Role |
| :--- | :--- | :--- |
| **ParkingLot** | Main entity grouping the cells. | Primary entry point for occupancy queries via `idParkingLot`. |
| **ParkingSpace** | Weak entity dependent on a `ParkingLot`. | Stores real-time status for high-speed availability lookups. |
| **AdminUser** | Independent entity for logistics/security staff. | Manages sessions; uses `password` for security. |
| **StatusUpdate** | Transactional/Bridge entity for auditing. | Connects `ParkingSpace` and `AdminUser` to create an immutable operational log. |


---



## 📌 MOCK-UPS

### Static Mock-up Screens

<table>
  <tr>
    <td align="center">
      <img width="250" alt="Screen 1" src="https://github.com/user-attachments/assets/56703183-71b9-46e4-be5c-d49c899a40c0" />
    </td>
    <td align="center">
      <img width="250" alt="Screen 2" src="https://github.com/user-attachments/assets/a8c5dfa0-234a-457c-bbd6-2ec47af5d4b6" />
    </td>
    <td align="center">
      <img width="250" alt="Screen 3" src="https://github.com/user-attachments/assets/3c339920-2e49-4887-9168-a7e18d083926" />
    </td>
    <td align="center">
      <img width="250" alt="Screen 4" src="https://github.com/user-attachments/assets/355e778d-4a27-44b2-a175-1b1e86ca2dce" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="250" alt="Screen 5" src="https://github.com/user-attachments/assets/4afdbea3-6177-4f93-8430-807fdfcc2438" />
    </td>
    <td align="center">
      <img width="250" alt="Screen 6" src="https://github.com/user-attachments/assets/fcfbde22-76e3-44c4-8c5e-401f7ad234fd" />
    </td>
    <td align="center">
      <img width="250" alt="Screen 7" src="https://github.com/user-attachments/assets/c558edd5-0515-46fb-a260-e4a1bbae2a5d" />
    </td>
    <td align="center">
      <img width="250" alt="Screen 8" src="https://github.com/user-attachments/assets/892a8a1c-79f1-4e6c-8cae-1a68542c5c31" />
    </td>
  </tr>
</table>
---

### Functional View of the Mock-up

> 🔗 **Demo interactivo:** https://rp.mockplus.com/rps/q186dwyxUk/OiaN_ToSN1? Please view 《Parking EAFIT》

---

### User Flow and Interface Description

The interaction flow of the **Parking EAFIT – Real-time Monitoring System** begins on the main access screen. On this page, users are introduced to the platform through a brief overview explaining that the system provides intelligent monitoring of parking spaces across the university campus, allowing users to check parking availability, waiting times, and occupancy trends in real time.

On the right side of the interface, users must select their role in the system, which determines their level of access and the functionalities they will have within the platform.

---

### Available Roles

| Role | Access Type |
|------|-------------|
| 🎓 Student | Read-Only |
| 👨‍🏫 Professor | Read-Only |
| 👷 Employee | Read-Only |
| 🛠️ Administrative | Edit Mode |

Once the role is selected, the system redirects the user to the main parking monitoring dashboard.

---

###  Read-Only Access — Students, Professors & Employees

Users with these roles can view real-time parking information but **cannot modify any data**. Within the main dashboard, users can observe:

**Visual Parking Map**
- 🟢 **Green** — Available space
- 🔴 **Red** — Occupied space

**Key System Indicators**
- Number of available parking spaces
- Occupancy percentage
- Average vehicle dwell time
- Estimated waiting time to find a parking spot

**Analytical Charts**
- Hourly occupancy trend
- Weekly occupancy trend
- Annual occupancy trend

---

###  Administrative Access — Edit Mode

If the user selects the **Administrative** role, the system requires authentication using an **institutional email and password**. After successful login, the administrator gains access to additional functionalities:

-  Edit the status of parking spaces directly on the parking map
-  Manually change a space from occupied to available (or vice versa)
-  Save changes to update the system data
-  Monitor parking metrics and traffic conditions across campus

---

###  Footer — Institutional Information

At the bottom of the interface, the platform displays a footer with important campus information:

-  Emergency contact lines
-  Campus security contact
-  Institutional location details
-  Social or institutional links

This ensures users always have quick access to important campus information while using the system.

## 📌 REQUIREMENTS

## 📌 VIDEO
https://youtu.be/6f31y2x-ct0?feature=shared

## 📌 MANAGEMENT
[AGILE CEREMONIES](https://eafit-my.sharepoint.com/:x:/g/personal/iocampos1_eafit_edu_co/IQDOBbCrW3gCRoMfEtMsT5EYASkCPHYhfVlAYQKAIaajH-k?e=bzKLRK)

## 📌 REFERENCES



