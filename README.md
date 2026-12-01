
# Campus Events Management System

A web-based application designed to simplify and streamline the management of campus events. The platform provides a centralized system where students can discover upcoming events, register for activities, and stay informed about campus happenings, while event organizers can efficiently create, manage, and monitor events.

## 📌 Project Overview

Campus Events Management System is developed to improve communication and coordination between students, event organizers, and administrators within a college campus.

The system replaces traditional manual event management processes with a digital platform that makes event discovery, registration, and administration easier and more organized.

## ✨ Features

### Student Module
- Browse upcoming and ongoing campus events.
- View detailed event information, including date, time, venue, and description.
- Register for events through the platform.
- View registered events and registration status.
- Explore events organized by different departments and clubs.
- Receive event announcements and updates.

### Event Organizer Module
- Create and publish new campus events.
- Update event information and schedules.
- Manage event registrations and participant lists.
- Monitor the number of registered participants.
- Manage event capacity and registration deadlines.
- View event-related information through an organizer dashboard.

### Administrator Module
- Manage student and organizer accounts.
- Create, update, and delete events.
- Monitor all campus events and registrations.
- Manage event categories and departments.
- Maintain centralized control over the platform.

### General Features
- User authentication and role-based access.
- Responsive and user-friendly interface.
- Centralized event information.
- Organized event registration management.
- Search and filter events by category, date, or department.

## 🛠️ Technology Stack

The project can be implemented using the following technologies:

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the application |
| CSS3 | Styling and responsive design |
| JavaScript | Client-side functionality |
| Django | Backend development and application logic |
| SQLite | Database management |
| Git | Version control |
| GitHub | Source code hosting and collaboration |

## 🏗️ System Architecture

The application follows a client-server architecture.

1. **Frontend:** Provides the user interface for students, organizers, and administrators.
2. **Backend:** Handles authentication, event management, registrations, and business logic.
3. **Database:** Stores user information, event details, and registration records.

The frontend communicates with the backend, which processes requests and interacts with the database to retrieve or update information.

## 📂 Project Structure

```text
Campus-Events/
│
├── manage.py
├── requirements.txt
├── db.sqlite3
│
├── campus_events/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── events/
│   ├── migrations/
│   ├── templates/
│   ├── static/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   └── tests.py
│
├── README.md
└── .gitignore
```

*The directory structure may vary depending on the implementation.*

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Ensure that the following are installed:

- Python 3.10 or later
- Git
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/campus-events.git
```

Navigate to the project directory:

```bash
cd campus-events
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Create an Administrator Account

```bash
python manage.py createsuperuser
```

Follow the prompts to create your administrator credentials.

### 6. Run the Development Server

```bash
python manage.py runserver
```

### 7. Access the Application

Open your browser and navigate to:

- Application: http://127.0.0.1:8000/
- Django Admin: http://127.0.0.1:8000/admin/

## 🗄️ Database Design

The system can include the following entities:

| Entity | Description |
|---|---|
| User | Stores student, organizer, and administrator information. |
| Event | Stores event details such as title, description, date, time, venue, and capacity. |
| Registration | Stores student registrations and their associated events. |
| Category | Organizes events into categories such as technical, cultural, and sports. |
| Department | Stores department information associated with events and users. |

### Relationships

- A user can register for multiple events.
- An event can have multiple registered participants.
- Each registration connects one user with one event.
- An event may belong to a specific category or department.

## 🔐 Authentication and Authorization

The system supports role-based access control to ensure that users can access only the features permitted for their roles.

| Role | Access |
|---|---|
| Student | Browse events and manage registrations. |
| Organizer | Create events and manage participants. |
| Administrator | Manage users, events, and platform settings. |

## 🚀 Future Enhancements

The following features can be introduced in future versions:

- Email notifications and event reminders.
- QR code-based event registration and attendance tracking.
- Online event feedback and rating system.
- Event search, sorting, and advanced filtering.
- Event analytics and participation reports.
- Certificate generation for event participants.
- Integration with college calendars.
- Mobile application support.
- Payment integration for paid events.

## 🎯 Project Objectives

- Provide a centralized platform for campus event management.
- Simplify event discovery and registration for students.
- Reduce manual administrative work.
- Improve communication between students and event organizers.
- Maintain organized records of events and participants.
- Enhance student participation in campus activities.

## 📚 Learning Outcomes

Through this project, the following concepts can be explored:

- Web application development.
- Client-server architecture.
- Database design and relationships.
- CRUD operations.
- Authentication and authorization.
- Backend development using Django.
- Version control using Git and GitHub.
- Software development and project organization.

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a new branch for your feature.
3. Make your changes.
4. Commit and push your changes.
5. Open a pull request.

## 📄 License

This project is developed for educational purposes as part of a college project.

## 👨‍💻 Author

**Balaji**

Computer Science and Engineering Student

---

⭐ If you find this project useful, consider giving the repository a star!
