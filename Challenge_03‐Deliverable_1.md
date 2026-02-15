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

### 1.4. Limitations

## 📌 REFERENCES

## 📌 SPECIFIC REQUIREMENTS
### 3.1 Functions
1.	When the user accesses the landing page, the system shall display two distinct login buttons distinguishing between Student and Administrative roles.
2.	When the user submits the login form, the system shall validate the institutional credentials against the university SSO directory.
3.	If the authentication process returns a success status, the system shall redirect the user session to the main dashboard page immediately.
4.	After the login is successfully verified, the system shall retrieve the specific user role (Student or Employee) to determine interface permissions.
5.	When the user clicks the logout button, the system shall delete the active session tokens from the local device cache.
6.	While loading the main dashboard, the system shall display a top notification banner highlighting the parking lot with the highest availability.
7.	If the application detects a mobile device screen, the system shall adjust the login form width to fit the viewport size (Responsive Design).
8.	In case the logged-in user possesses the "Administrative" role, the system shall enable the manual editing tools to update the availability status of any spot.
9.	When the user navigates to any parking view, the system shall display the number of available spots per zone in real-time.
10.	Where the map interface is rendered, the system shall mark the vehicle entrance location using a specific graphical icon.
11.	While rendering the parking grid on the map, the system shall color-code the individual cells (Green for free, Red for occupied) to indicate real-time status.
12.	In case the user selects a specific parking zone, the system shall show the detailed availability count distinguishing between covered and uncovered spaces.
13.	If the parking occupancy counter reaches the total capacity, the system shall switch the status indicator light from green to red.
14.	When the user selects a fully occupied parking lot, the system shall display an approximate waiting time calculated based on the exit rate.
15.	After the administrator modifies a spot status, the system shall update the map view globally for all active users in real-time.
16.	If the occupancy counter of a parking zone reaches its maximum capacity, the system shall switch the zone status indicator to “Unavailable” mode.
17.	While the user is logged into the system, the system shall allow navigation between the available main functions through the primary menu interface within 2 clicks.
18. 	When the user selects an option from the main menu, the system shall display the corresponding function screen within 2 seconds.
19.	When the Student requests parking zones ordered by availability, the system shall sort the list of zones in ascending order based on occupancy percentage and display the zone with the lowest occupancy first.

### 3.2 Usability Requirements

### 3.3 Logical Database Requirements

### 3.4 Constraints

## 📌 VIDEO

## 📌 MANAGEMENT