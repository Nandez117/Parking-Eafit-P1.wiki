## 📌 INTRODUCTION

### 1.1 Product perspective

**a) System interfaces:**

The system will initially work as an independent entity, but it is designed to work within the EAFIT digital ecosystem. We plan a future connection with the official EAFIT website. Additionally, the system will need an interface with the institutional authentication system (EAFIT SSO) to validate users. This allows us to separate access permissions and ensures that only the active community (students, employees, professors) can access the platform, following the "Target Group" defined in the Product Vision.

**b) User interfaces:**

1. Authentication Module (Login):
This is the first screen. Its main function is to identify the user role (Student/Professor or Administrative). This determines the permissions and actions allowed in the app (viewing vs. updating status).

2. Main Interface (Dashboard):

* Designed for quick navigation, composed of:
* Navbar: Contains direct links to the subpages of each parking zone.
* Real-Time Alert System: A banner that informs the user which parking lot has the most availability at that moment.
* Navigation Cards: Visual elements with buttons that redirect to specific zones, making it easy to use on mobile devices.
* Footer: Contains legal information (copyright) and a support channel (help number) to report issues.

3. Parking Detail Interface:
This is the operational view of the system. Its behavior adapts to the user role:
For Students/Professors: Allows them to view the map of the selected parking lot, check the estimated wait time, and see the total available spaces.
For Administrative: Enables controls to change the status of parking spots in the system, showing changes in real-time.

4. Help and Support Interface:
A module designed to help the user. It includes a quick guide on how the app and its symbols work. It also provides a direct communication channel (phone numbers) with security staff to report incidents or ask for help.

**c) Hardware interfaces:**
* The product follows the rule of "no complex hardware."
* Client Devices: Smartphones (Android/iOS) for drivers to check availability in real-time.
* Administrative Devices: Mobile phones or tablets used by administrative or security staff to register changes in the parking status (State and ParkingSpace in the diagram). Also, computers or laptops for system updates and improvements.

**d) Software interfaces:**

Database Management System: The system will interact with a relational database (as seen in the ER diagram with entities like ParkingLot, Zone, ParkingSpace) to save capacity and availability information.

**e) Communications interfaces:**
The system requires an active internet connection to guarantee "real-time visibility" as stated in the business needs. The communication protocol will be standard (HTTP/HTTPS) to exchange data between the client app and the server.

**f) Memory:**
Since the application handles light data (status and coordinates) and does not do heavy processing, the memory consumption on user devices will be low.

**g) Operations:**
* The system operation depends on a semi-manual strategy. The "Administrative" user plays a key role in keeping the information true. This reduces decision pressure but keeps human control. In the future, we want the change of status to be handled by digital sensors.
* The system must support high traffic (concurrency) during the day.

**h) Site adaptation requirements:**
The software must be configured specifically for EAFIT University. The ParkingLot and Zone entities from the domain model must be filled with real information about the parking lots (e.g., Engineering Parking, Language Center Parking) and their specific capacities.

### Block diagram

<img width="826" height="441" alt="BlockDiagram" src="https://github.com/user-attachments/assets/f82e148e-924d-4529-906b-67db425542fc" />

### 1.2 Product functions
The Parking EAFIT P1 system is a web-based solution designed to streamline the parking search process within the university campus. The product provides the following core functions to enhance user decision-making and administrative control:
* Differentiated Authentication System: The system manages secure access through institutional credentials, providing two distinct entry paths for Students and Administrative staff. It integrates with the university's authentication logic to ensure that user sessions are handled securely and permissions are assigned based on the user's specific role.
* Interactive Real-Time Availability Mapping: The application renders dynamic 2D maps for the three main campus parking lots (Engineering, Central, and Language). These maps visualize real-time occupancy by color-coding individual spots (Green for available, Red for occupied), allowing users to identify free spaces before physical arrival.
* Intelligent Demand Forecasting: To optimize user time, the system calculates and displays an approximate waiting time for each parking lot based on current vehicle exit rates. Additionally, a centralized dashboard highlights the parking zone with the highest immediate availability via a smart notification banner.
* Administrative Spot Management: The system provides administrative users with specialized tools to manually override spot statuses. This allows staff to block spaces for maintenance or specific events, with the changes propagating instantly as read-only data to all student interfaces to maintain information integrity.
* Cross-Platform Responsive Experience: Built with a mobile-first approach using Bootstrap, the system ensures full functionality across smartphones, tablets, and desktops. The interface incorporates EAFIT's official visual identity and provides constant access to institutional contact information and campus location details through a persistent footer.


### 1.3 User Characteristics

The system is designed for three different groups of users, each with different skills and needs:

**1. EAFIT Community Drivers (Students, Professors, and Employees)**

* Profile: Men and women between 17 and 70 years old.
* Education: University students (undergraduate and graduate) and professionals.
* Tech Experience: High. They use mobile phones often. They are very familiar with fast touch screens.
* Constraints: They operate under time pressure (the "Stressed Driver" profile). They do not like slow or difficult apps because they usually use the app while looking for parking or right before leaving home.
* Accessibility Needs: Direct. The app needs to be easy to read quickly (big icons, clear colors) so it does not distract them while driving.

**2. Security and Operations Staff (Administrative)**

* Profile: Staff in charge of parking logistics.
* Education: High school or technical education.
* Tech Experience: Variable (Low to Medium). They need very little training to use the system.
* Constraints: Their main job is controlling physical traffic, not looking at a screen. The tool for them must have big buttons and work with just one click so it does not interrupt their work.

**3. Occasional Visitors**

* Profile: People from outside the university.
* Tech Experience: Unknown / Variable.
* Characteristics: They do not know the layout of the campus (names of buildings or zones), so they depend completely on the visual map to guide them.


### 1.4. Limitations

**a) Regulatory Policies:**
The system must strictly follow the "Habeas Data" law and EAFIT's privacy rules because it handles institutional emails.

**b) Hardware Limitations:**
Connectivity: The system depends on the user's internet connection (4G/5G or EAFIT Wi-Fi). In difficult areas like underground parking (basements), the signal might fail, preventing real-time updates.
* No Sensors: Since we do not use automatic sensors in every spot, the system's accuracy initially depends on humans (manual updates by the staff).
* Battery: The devices used by the guards run on batteries. If they run out of power, the process stops.
* Screen: The app must look good on small screens (mobile phones). It cannot be designed only for computers or tablets.

**c) Interfaces to other applications**:
The login depends on EAFIT's authentication services. If the university system is down, users cannot log in to the app.

**d) Parallel Operation:**
The system works at the same time as the physical manual operation. Even if the app says "Full," the physical guard has the final authority at the gate. The software does not replace the physical barrier or the guard; it only gives information.

**e) Audit functions:**
In the future, the system must record who changed the status of a parking spot. If a guard marks a spot as "Full" by mistake, we need a record (log) of which administrative user did it and at what time.

**f) Control functions:**
Strict separation of roles: A student can never change a parking spot status to "Free." The system must block these functions for non-administrative users.

**g) Signal handshake protocols:**
The app uses standard network protocols (HTTP/HTTPS). It depends on the stability of the campus Wi-Fi or 4G. If the network connection fails, real-time updates stop.

**h) Quality requirements (Reliability):**
There is a small time delay (latency) between the moment a car parks and the moment the guard updates the status in the app.

**i) Criticality of the application:**
Medium/Low Criticality: If the app fails, nobody dies and no massive amount of money is lost, but it causes traffic and annoyance at the university. It is a support tool, not a mission-critical system.

**j) Safety considerations:**
The app is designed not to distract the driver. It uses big buttons and clear colors (Green/Red) so it can be understood with a quick glance and does not cause accidents.

**k) Physical/mental consideration:**
Cognitive Load: The average driver arrives at the university with high levels of stress and anxiety about time (classes/meetings). The application must not require complex thinking.

## 📌 REFERENCES
This section explains why we are making this system and the information we used to plan it.

a) User Survey Results
We did a survey with people at the university to see if they need this software. These are the most important results:

User Profile: Most people who answered have their own car or motorcycle and use the university parking lots.

Main Problems: 85% of users say that finding a free parking spot is "difficult" or "very difficult" during busy hours.

Most Crowded Areas: The "Ingenierías" and "Central" parking lots are almost always full.

App Usage: 92% of the people said they would use a mobile app or a website to check for free spots before they arrive at the campus.

b) Background Information
This project is part of EAFIT’s "Smart Campus" plan. We are using a tool called Django to build the system because it is very strong, safe, and it can handle many users at the same time.

c) Problems to Solve
The system wants to fix these specific problems:

Wasted Time: Students and workers spend a lot of time waiting in lines and about 10 to 15 minutes looking for a place to park.

Traffic Jams: There are too many cars waiting inside the university, and this blocks the roads.

No Information: Right now, the university does not have exact numbers or data to help improve how cars move inside the campus.

## 📌 SPECIFIC REQUIREMENTS
### 3.1 Functions
* FR01.	When the user accesses the landing page, the system shall display two distinct login buttons distinguishing between Student and Administrative roles.
* FR02.	When the user submits the login form, the system shall validate the institutional credentials against the university SSO directory.
* FR03.	If the authentication process returns a success status, the system shall redirect the user session to the main dashboard page immediately.
* FR04.	After the login is successfully verified, the system shall retrieve the specific user role (Student or Employee) to determine interface permissions.
* FR05.	When the user clicks the logout button, the system shall delete the active session tokens from the local device cache.
* FR06.	While loading the main dashboard, the system shall display a top notification banner highlighting the parking lot with the highest availability.
* FR07.	If the application detects a mobile device screen, the system shall adjust the login form width to fit the viewport size (Responsive Design).
* FR08.	In case the logged-in user possesses the "Administrative" role, the system shall enable the manual editing tools to update the availability status of any spot.
* FR09.	When the user navigates to any parking view, the system shall display the number of available spots per zone in real-time.
* FR10.	Where the map interface is rendered, the system shall mark the vehicle entrance location using a specific graphical icon.
* FR11.	While rendering the parking grid on the map, the system shall color-code the individual cells (Green for free, Red for occupied) to indicate real-time status.
* FR12.	In case the user selects a specific parking zone, the system shall show the detailed availability count distinguishing between covered and uncovered spaces.
* FR13.	If the parking occupancy counter reaches the total capacity, the system shall switch the status indicator light from green to red.
* FR14.	When the user selects a fully occupied parking lot, the system shall display an approximate waiting time calculated based on the exit rate.
* FR15.	After the administrator modifies a spot status, the system shall update the map view globally for all active users in real-time.
* FR16.	If the occupancy counter of a parking zone reaches its maximum capacity, the system shall switch the zone status indicator to “Unavailable” mode.
* FR17.	While the user is logged into the system, the system shall allow navigation between the available main functions through the primary menu interface within 2 clicks.
* FR18. 	When the user selects an option from the main menu, the system shall display the corresponding function screen within 2 seconds.
* FR19.	When the Student requests parking zones ordered by availability, the system shall sort the list of zones in ascending order based on occupancy percentage and display the zone with the lowest occupancy first.
* FR20. While the user is viewing the parking grid, the system shall display a “Report Discrepancy” button for each parking. 


### 3.2 Usability Requirements
* UR01. The system shall use consistent terminology across all screens for parking-related concepts.
* UR02. The system shall apply a predefined color palette consistently across all application pages.
* UR03. When the user is in any submenu, the system shall provide a “Home” button that returns the user to the main dashboard in one click or tap.
* UR04. After the user submits a discrepancy report, the system shall display a confirmation message indicating successful submission.
* UR05. When displaying color-coded parking status, the system shall provide an alternative textual indicator for accessibility purposes.

### 3.3 Logical Database Requirements

* LDR01. When a new administrative user is registered, the system shall store a record in the Administrative entity containing the attributes: idAdministrative, username, password, email, phone, role, and lastLogin.
* LDR02. The system shall ensure that the email attribute in the Administrative entity is unique across all records.
* LDR03. The system shall ensure that the idAdministrative attribute in the Administrative entity is unique across all records.
* LDR04. The system shall grant read-only access to parking availability data to users assigned the Driver role.
* LDR05. The system shall grant read and write access to all database records to users assigned the Administrator role.
* LDR06. The system shall ensure that each parking space record contains only one active status free", "occupied", or "out of service" value at any given time.
* LDR7. The system shall update the stored status of a parking space immediately after receiving a valid sensor input.
* LDR8. The system shall ensure that each parking zone is associated with exactly one parking lot.
* LDR9. The system shall ensure that each parking space references exactly one vehicle type record.
* LDR10. The system shall associate each UpdateParkingSpace record with exactly one Administrative user.

### 3.4 Constraints
The development and operation of the Parking EAFIT P1 system are limited by the following technical and institutional boundaries:

Identity and Branding Standards:
The system's user interface must strictly adhere to the official EAFIT Visual Identity Manual, specifically using the institutional color palette (Primary Blue and Yellow) and authorized typography for all web elements.

Technological Stack (Frontend):
The application's responsive design must be implemented exclusively using the Bootstrap v5.3 framework to ensure compatibility across different screen resolutions and browser engines.

Authentication Protocol:
The software must rely on the university's existing Single Sign-On (SSO) infrastructure for user validation. The system is prohibited from creating independent student or employee accounts outside of the institutional directory.

Data Scope Limitation:
The system is restricted to managing information for only three specific parking lots: Engineering, Central, and Language. Any expansion to other campus zones is considered out of scope for this deliverable.

Language Constraint:
As part of the academic requirements for Project Integrador 1, the Software Requirements Specification (SRS) should be provided in English and the final system interface must be provided in Spanish.

## 📌 VIDEO

[VIDEO](https://youtu.be/6ehyZ6RXGIA)

## 📌 MANAGEMENT