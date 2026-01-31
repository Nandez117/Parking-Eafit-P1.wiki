## 📌Product Vision Board

To understand the "big picture" of our project, we have created a Product Vision Board. This document summarizes our entire strategy in one place.
Here, you can read about our Vision to reduce traffic at EAFIT and the specific Needs of our students and staff. We also explain our Business Goals, such as minimizing waiting times and helping security guards manage the campus better. It is the roadmap for our success.

[Product Vision Board](https://surl.li/fbiudu)


## 📌Domain Model 
To build a strong system, we designed a Domain Model. This diagram acts like a map for our database. It defines the main objects in our system, such as Parking Lots, Zones, and Administrators, and shows how they are connected. This structure helps us organize the information logically so the application can manage real-time data without errors.
[Domain Model ](https://drive.google.com/file/d/1yNQYdcyj6hEgPO95YUQRGB1wgfLYIwvC/view?usp=sharing)

### Domain Model Specifications

**1. Parking Lot**
This is the big physical place for parking (e.g., the "Engineering Parking Lot").
* It has a Name, a Location at the university, and a Description.
* Relationship: One Parking Lot has many Zones.

**2. Zone**
A Zone is a specific section inside a Parking Lot (e.g., "Zone A" or "Floor 1").
* It helps to organize the parking.
* It tracks the Total Capacity (max cars) and calculates the Available Capacity (free spots).
* Relationship: One Zone has many Parking Spaces.

**3. Parking Space**
This is the specific spot for one vehicle.
* Each space has a unique Code (like "A-101") so the user can find it.
* It also has a Size to know if it is big or small.
* Relationship: Each space belongs to one Zone.

**4. State**
This describes the status of a parking space right now.
* The StateName can be "Available," "Occupied," or "Maintenance."
* Relationship: One State can be assigned to many Parking Spaces log entries.

**5. Type**
This tells us what kind of vehicle can use the spot.
* The VehicleNameType can be "Car," "Motorcycle," or "Bicycle."
* Relationship: One Type describes many Parking Spaces.

**6. Administrative**
This is the person who manages the parking lot.
* Instead of a login, the system stores their contact info: Name, Role, Email (optional), and Phone (can be more than one number).
* Relationship: An Administrator creates "Updates."

**7. Update Parking Space**
This is a record of a change. It is very important for history.
* When a status changes (e.g., from "Available" to "Occupied"), the system creates a record here.
* It saves the DateTime and an Observation (a note).
* Relationship: It connects the Parking Space, the new State, and the Administrator who made the change.

---

### Technical Data Details

**Attribute Multiplicity (Administrative Entity)**
We have specific rules for contact details in the Administrative table:
* **Email [0..1]:** This means it is optional. An administrator can have one email address or no email at all.
* **Phone [1..*]:** This means it is mandatory. An administrator must have at least one phone number, but they can also have many numbers (e.g., a mobile phone and an office phone).

**Derived Attribute (Zone Entity)**
* **/availableCapacity:** This is a derived attribute, identified by the slash symbol (`/`). This value is not typed manually. The system calculates it automatically in real-time by taking the `totalCapacity` and subtracting the currently "Occupied" spaces.


## 📌Deployment Diagram
To ensure a robust physical architecture, we designed a Deployment Diagram. This diagram acts like a map for our hardware and software distribution. It defines the physical nodes—such as the Students' Smartphones, Guard Tablets, and Servers—and shows how the software artifacts are deployed on them. This structure helps us understand the network topology and communication protocols required for real-time updates.

[Deployment Diagram](https://mermaid.ai/d/888a19b8-512b-4969-89cb-73ffbfd8851c)

Deployment Specifications

**1. User Device (Student/Staff Smartphone)**
This represents the personal mobile devices used by the university community.

* Artifact: Parking Client App.

* Function: It allows users to view the real-time status of parking zones.

* Goal: To fulfill the vision of reducing traffic by checking availability before arriving.

**2. Admin Device (Guard Tablet/PDA)** 
This is the hardware used by the security guards located at the parking lot entrances.

* Artifact: Admin Update Module.

* Function: It provides the interface for the Administrator to register state changes (e.g., "Occupied", "Available").

* Relationship: It sends manual Update Parking Space records to the server.

**3. Application Server** 
This is the central server where the business logic resides.

 * Artifact: Parking System API.

 * Artifact: Capacity Calculator. This specific component handles the logic for the derived attribute /availableCapacity, automatically calculating free spots based on total capacity minus occupied spaces.

* Relationship: It acts as the bridge between the user interfaces and the database.

**4. Database Server**
This node is dedicated to data persistence to ensure security and performance.

 * Artifact: Parking DBMS (Database Management System).

 * Function: It stores all the entities defined in the Domain Model, including historical logs of Update Parking Space.

---

Technical Communication Details
Communication Protocols To ensure secure and efficient data transfer between nodes, we established specific protocols:

* HTTP/JSON (Client to Server): Both the User and Admin devices communicate with the Application Server using standard HTTP requests, exchanging data in JSON format for lightweight transmission.

* JDBC/SQL (Server to Database): The Application Server connects to the Database Server using a direct JDBC connection to execute SQL queries for retrieving and saving parking states.