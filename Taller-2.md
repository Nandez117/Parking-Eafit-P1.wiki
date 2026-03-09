## USER HISTORIES + BOOTSTRAP + DATABASE

This page outlines the core functionalities of the Parking EAFIT P1 system from the perspective of our different end-users. These stories guide our development process to ensure we deliver value to students, staff, and security guards.

* Table of Contents

* US-01

* US-02

* US-03

* US-04

## 📌 US 01
## 📌 US 02

## 📌 US 03 – Parking Lot Status Monitoring (Integrated Backend)

**As a:** Security guard at EAFIT University  
**I want to:** View the current status of the parking lots (occupied and available spaces) retrieved from the database.  
**So that:** I can efficiently guide people entering the university.

---

## Technical Description

This functionality is the core of the **Parking EAFIT system**. Unlike previous versions, this implementation integrates a **SQLite data model** and **business logic in Django**, allowing the security staff to visualize real and updated data.

The system processes information from the **ParkingLot model** and renders it dynamically, enabling quick decision-making at the campus control points (gatehouses).

---

## How the System Works (System Logic)

### Data Persistence
Parking lot information (**Engineering, Central, and Languages**) is stored and managed in the project's official database.

### Automated Calculations
Through smart properties in the Python model, the system automatically calculates:

- **Available Spaces:** Total Capacity - Occupied Spaces
- **Logical Status:** Automatic classification between "Available" or "Full"

### Dynamic Visual Interface (Bootstrap 5)

**Dynamic Cards:**  
A card is generated for each record found in the database.

**Availability Indicator (Traffic Light System):**

- 🟢 **Green (Success):** Parking lot with available spaces.
- 🔴 **Red (Danger):** Parking lot at maximum capacity (Full).

---

## Acceptance Criteria (Gherkin)

### 1. **General status visualization**: 

  **Given** that the security guard accesses the monitoring system's main page,
  **When** the interface fully loads,
  **Then** the system must display individual cards for each parking lot (Engineering, Central, Languages) indicating the number of available and occupied spaces.

---

### 2. **Information update**: 

  **Given** that the monitoring system is active,
  **When** a change in parking lot occupancy is registered in the database,
  **Then** the information displayed on the guard's screen must update automatically to reflect the current status (in real-time or at the defined frequency).

### 2. **Clear visual interpretation**: 

  **Given** that the guard needs to interpret the information quickly,
  **When** observing the parking lot cards, 
  **Then** the system must show clear visual indicators (e.g., green buttons for "AVAILABLE" and red for "FULL") using Bootstrap classes to facilitate reading.

---

## Screenshot / Implementation View

<img width="1344" height="572" alt="image" src="https://github.com/user-attachments/assets/937df1db-ef5f-4f1d-8915-139c446f53b6" /><img width="1366" height="527" alt="image" src="https://github.com/user-attachments/assets/a468f1de-9ba0-4341-9e11-f3e043b85699" />
<img width="496" height="357" alt="image" src="https://github.com/user-attachments/assets/9d9d55ca-9c7e-46fc-bf4f-9daa797f41f2" />
<img width="1352" height="639" alt="image" src="https://github.com/user-attachments/assets/36ab7bcf-6358-4312-b510-8d9d7461633c" />


## 📌 US 04