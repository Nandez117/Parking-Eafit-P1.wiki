## 📌USER HISTORIES

This page outlines the core functionalities of the Parking EAFIT P1 system from the perspective of our different end-users. These stories guide our development process to ensure we deliver value to students, staff, and security guards.

* Table of Contents

* US-01

* US-02

* US-03

* US-04

## 📌US 01 – Approximate Waiting Time in Line

**As a parking lot user**  
I want to know the estimated waiting time in the entry queue  
So that I can make informed decisions before entering the campus.

---

**Description** 

This feature is part of the Parking EAFIT project and allows users to **view the estimated waiting time** at campus parking lots.  
The estimation helps users decide whether to enter the campus based on current vehicle flow.  

--- 

**How It Works** 

- Each parking lot shows its image and estimated waiting time in minutes.  
- Colors indicate the waiting time: **green = low**, **red = high**.  
- The system dynamically calculates the approximate waiting time.

---

**Example of the View** 

<img width="950" height="442" alt="homepage_preview" src="https://github.com/user-attachments/assets/5e3aa1de-7f74-41b8-9dce-1e776a92d543" />


---

**How to Run Locally** 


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
```

## 📌US 02 – General availability check before admission

**As a member of the university community**  
I want to chech parking availability before entering the campus
So that I can avoid congestion at the gatehouses and find a space quickly

---

**Description** 

This feature is part of the Parking EAFIT project and allows users to **view the available slots** at campus parking lots.  
The free space's with help users to know lots on the parkings of the university

--- 

**How It Works** 

- Each parking lot shows its image and available slots.  
- Colors indicate the waiting time: **green = high**, **red = low**.  
- The system dynamically show's the availability from each parking lot.

---

**Screenshot / Example View** 

<img width="950" height="442" alt="Captura de pantalla 2026-02-07 132944" src="https://github.com/user-attachments/assets/7df69427-4aed-4103-b2e7-2534dfca2556" />
