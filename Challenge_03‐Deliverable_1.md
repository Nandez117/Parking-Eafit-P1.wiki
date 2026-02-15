## 📌 INTRODUCTION

### 1.1 Product perspective


### 1.2 Product functions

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

### 3.2 Usability Requirements

### 3.3 Logical Database Requirements

### 3.4 Constraints

## 📌 VIDEO

## 📌 MANAGEMENT