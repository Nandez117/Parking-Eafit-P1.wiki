## Product Vision Board

To understand the "big picture" of our project, we have created a Product Vision Board. This document summarizes our entire strategy in one place.
Here, you can read about our Vision to reduce traffic at EAFIT and the specific Needs of our students and staff. We also explain our Business Goals, such as minimizing waiting times and helping security guards manage the campus better. It is the roadmap for our success.

[Product Vision Board](https://surl.li/fbiudu)


## Domain Model 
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





## Deployment Diagram