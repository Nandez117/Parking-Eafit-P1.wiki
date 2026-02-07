## 📌USER HISTORIES

This page outlines the core functionalities of the Parking EAFIT P1 system from the perspective of our different end-users. These stories guide our development process to ensure we deliver value to students, staff, and security guards.

* Table of Contents

* US-01

* US-02

* US-03

* US-04

US-01: 

Visual Reference

US-02: 

Visual Reference

US-03: 

Visual Reference

US-04: 

Visual Reference



# US 08 – Approximate Waiting Time in Line

## User Story

**As a parking lot user**  
I want to know the estimated waiting time in the entry queue  
So that I can make informed decisions before entering the campus.

---

## Acceptance Criteria

- The system estimates the waiting time based on vehicular flow.  
- The information is displayed clearly to the user.  
- The estimation helps the user decide whether to enter the campus or not.

---

## Priority (MoSCoW)

**Should Have**

---

## Sprint

**Backlog**

---

## Project Description

This feature is part of the Parking EAFIT project and allows users to **view the estimated waiting time** at campus parking lots.  
The estimation helps users decide whether to enter the campus based on current vehicle flow.  

### How It Works

- Each parking lot shows its image and estimated waiting time in minutes.  
- Colors indicate the waiting time: **green = low**, **red = high**.  
- The system dynamically calculates the approximate waiting time.

---

## Screenshot / Example View


---

## How to Run Locally

1. Clone the repository and switch to the `IsaC` branch:

```bash
git clone -b IsaC https://github.com/Nandez117/timeparkingproject.git
Enter the project folder:

cd timeparkingproject
(Optional but recommended) Create a virtual environment:

python -m venv venv
Activate the virtual environment:

Windows:

venv\Scripts\activate
Linux / Mac:

source venv/bin/activate
Install Django:

pip install django
Apply migrations:

python manage.py migrate
Run the server:

python manage.py runserver
Open a browser and go to:

http://127.0.0.1:8000/