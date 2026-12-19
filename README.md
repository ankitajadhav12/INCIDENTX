# IncidentX – Smart Incident Management Platform

<p align="center">
  <strong>A Smart Platform for Real-Time Incident Reporting, Monitoring and Management</strong>
</p>

## 1. About the Project

IncidentX is a web-based Smart Incident Management Platform developed to simplify the reporting, monitoring and management of real-world incidents.

The platform allows citizens to report incidents such as road accidents, fires, damaged roads, water leakage, electrical hazards and medical emergencies.

Authorities can view reported incidents, assign responders, monitor incident status and coordinate resolution through a centralized dashboard.

The main objective of IncidentX is to improve communication between citizens and authorities and enable faster, more organized incident management.

## 2. Objectives

- Provide a centralized platform for incident reporting.
- Enable citizens to report incidents with location and images.
- Help authorities monitor incidents in real time.
- Improve coordination between authorities and responders.
- Prioritize incidents according to severity.
- Identify incident hotspots using geographical data.
- Reduce incident response time.

## 3. Key Features

### Citizen Module
- User registration and login.
- Report new incidents.
- Select incident categories.
- Add incident descriptions and photographs.
- Submit incident location.
- Track incident status.
- View incident updates.

### Incident Management
- Centralized incident monitoring.
- Categorization of reported incidents.
- Severity and priority management.
- Incident assignment to responders.
- Status tracking and history.
- Incident location visualization.

### Interactive Map
- Display incidents on an interactive map.
- View geographical incident locations.
- Identify areas with frequent incidents.
- Filter incidents based on categories and status.
- Monitor incident distribution geographically.

### Authority Dashboard
- View all reported incidents.
- Verify incident information.
- Assign responders to incidents.
- Update incident status.
- Manage incident priorities.
- Monitor ongoing and unresolved incidents.

### Analytics and Reports
- Total reported incidents.
- Resolved and pending incidents.
- Incident category statistics.
- Geographical hotspot analysis.
- Response-time monitoring.
- Visual reports and charts.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| MySQL | Database management |
| HTML5 | Website structure |
| CSS3 | Website styling |
| JavaScript | Frontend functionality |
| Bootstrap | Responsive UI |
| Leaflet.js | Interactive maps |
| OpenStreetMap | Geographical map data |
| Flask-SocketIO | Real-time communication |
| Chart.js | Data visualization |
| Flask-Login | User authentication |

## 5. System Architecture

IncidentX follows a three-layer architecture.

**1. Presentation Layer**

HTML, CSS, JavaScript and Bootstrap provide the user interface for citizens, authorities and responders.

**2. Application Layer**

Python Flask handles authentication, incident reporting, incident processing, responder assignment and status management.

**3. Database Layer**

MySQL stores user information, incident details, locations, assignments, notifications and incident history.

## 6. Working of the Project

1. A citizen registers and logs into IncidentX.
2. The citizen reports an incident by entering its details.
3. The citizen selects the incident category and severity.
4. The incident location and supporting images are submitted.
5. The system stores the incident information in the MySQL database.
6. Authorities view the reported incident on their dashboard.
7. Authorities assign an appropriate responder.
8. The responder works on resolving the incident.
9. Incident status is updated throughout the process.
10. Citizens can track the progress of their reported incidents.

## 7. Database Management

MySQL is used to store and manage application information.

### Main Database Tables

| Table | Description |
|---|---|
| users | Stores user information |
| incidents | Stores reported incidents |
| incident_categories | Stores incident categories |
| incident_images | Stores incident image references |
| responders | Stores responder information |
| assignments | Stores responder assignments |
| status_history | Maintains incident status history |
| notifications | Stores notifications |
| incident_locations | Stores geographical information |

## 8. Installation and Setup

### Prerequisites

- Python 3.x
- MySQL Server
- Visual Studio Code
- Web browser
- Git

### Step 1: Clone Repository

```bash
git clone <repository-url>
cd IncidentX
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure MySQL

1. Start the MySQL server.
2. Create the IncidentX database.
3. Configure database credentials in the environment configuration file.
4. Ensure the required database tables are created.

### Step 5: Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000/
```

*Note: Use the actual Flask entry-point filename and database configuration provided in your repository.*

## 9. Advantages

- Simplifies incident reporting.
- Improves communication between citizens and authorities.
- Enables geographical incident monitoring.
- Helps prioritize emergency situations.
- Improves responder coordination.
- Provides centralized incident records.
- Supports data-driven decision-making.

## 10. Future Scope

- AI-based incident classification.
- Automatic emergency notifications.
- Mobile application integration.
- Advanced geographical hotspot prediction.
- Integration with emergency services.
- GPS-based responder tracking.
- Advanced incident analytics.

## 11. Applications

IncidentX can be useful for:

- Municipal corporations.
- Emergency response departments.
- Disaster management authorities.
- Road safety departments.
- Public infrastructure management.
- Local government organizations.

## 12. Disclaimer

IncidentX is an academic project developed for educational and demonstration purposes. It is designed to support incident reporting and management and does not replace official emergency response services.

## 13. Project Information

| Field | Details |
|---|---|
| Project Name | IncidentX |
| Project Type | Smart Incident Management Platform |
| Domain | Web Development |
| Backend | Python Flask |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Database | MySQL |
| Mapping | Leaflet.js and OpenStreetMap |
