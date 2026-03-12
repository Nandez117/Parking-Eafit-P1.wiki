## 📌 ARQUITECTURE & DATA

### 1.1 DEPLOYMENT DIAGRAM

[DEPLOYMENT DIAGRAM](https://mermaid.ai/d/dd66bef4-bd65-456d-aa0a-9e64dfeaffe2)

The deployment architecture for the **Parking EAFIT P1** system follows a client-server web model designed for simplicity, rapid development, and high accessibility. The diagram illustrates the following key nodes and technology choices:

* **Client Nodes (Student & Admin Devices):** Both the Student UI and the Admin Dashboard are accessed via standard web browsers (Chrome, Firefox, Safari). The frontend is built using **Bootstrap v5.3** and vanilla **JavaScript**, ensuring a lightweight, responsive design that adapts seamlessly to both smartphones and tablets without requiring native app installations.
* **Web Application Server:** The core logic is hosted on an **Ubuntu 22.04 LTS** server environment. It uses **Gunicorn 21.x** as the WSGI HTTP server to communicate with the **Django Framework v5.x** (running on **Python 3.11**). Django was selected for its robust Model-View-Template (MVT) architecture and built-in security features.
* **Database (Local File System):** For data persistence, we are utilizing **SQLite 3.43**. Unlike traditional standalone database servers, SQLite operates as a local file (`db.sqlite3`) within the server's file system. This approach significantly reduces infrastructure complexity and costs, which is ideal for the current scope of this academic project while maintaining full SQL relational capabilities through the Django ORM.
* **External System (EAFIT SSO):** To streamline access and enhance security, the system integrates via HTTPS with the **EAFIT Institutional Directory (SSO)**. This prevents the need for a separate authentication database, allowing users to securely log in using their existing university credentials.

All communications between the clients, the application server, and the external SSO are secured using standard **HTTPS (TCP port 443)** protocols to protect user data and session integrity.

**Disclaimer:** Please note that this architecture represents an initial design proposal for our academic project. This is not a final product, and all components, technologies, and structural decisions outlined below are subject to change in every aspect as the development and testing phases evolve.

### 1.2 

### 1.3 

## 📌 MOCK-UPS

## 📌 REQUIREMENTS

## 📌 VIDEO

## 📌 MANAGEMENT

