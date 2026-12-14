# Eventora 🎟️

**A Modern Event Ticketing Platform**

Eventora is a full-stack event ticketing platform that allows organizers to create and manage events, attendees to discover events and purchase tickets, and event staff to verify tickets using QR code scanning.

The platform is built with a React frontend and a Spring Boot backend, with Keycloak handling authentication and authorization.

## ✨ Features

- **Event Management** – Create and manage events.
- **Ticket Booking** – Browse events and purchase tickets.
- **QR Code Tickets** – Generate tickets with QR codes.
- **Ticket Verification** – Scan and validate tickets at event venues.
- **Authentication & Authorization** – Secure user authentication through Keycloak.
- **Role-Based Access** – Support different user roles for organizers, attendees, and staff.
- **Responsive Interface** – React-based frontend built with Vite.

## 🛠️ Tech Stack

### Frontend
- React
- JavaScript / TypeScript (depending on the actual source files)
- Vite
- HTML & CSS

### Backend
- Java 21
- Spring Boot 3.4.4
- Spring Security
- Keycloak
- Maven

### Database & Infrastructure
- PostgreSQL
- Docker
- Docker Compose

## 📁 Project Structure

```text
Eventora/
├── backend/       # Spring Boot backend
├── frontend/      # React frontend
├── docs/          # Project documentation
└── README.md
```

## ⚙️ Prerequisites

Make sure you have the following installed:

- Java JDK 21
- Node.js 20 or later
- Docker
- Git

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd Eventora
```

### 2. Start the supporting services

```bash
cd backend
docker compose up -d
```

### 3. Run the backend

```bash
./mvnw spring-boot:run
```

On Windows, use:

```powershell
.\mvnw.cmd spring-boot:run
```

### 4. Run the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at:

http://localhost:5173

## 🔐 Authentication Configuration

Eventora uses Keycloak for authentication.

Before running the application, configure the required Keycloak realm and client to match the backend issuer URI and frontend OIDC configuration.

The default configuration expects:

- Realm: `event-ticket-platform`
- Client: `event-ticket-platform-app`

Make sure the Keycloak configuration matches your local environment.

## 🌐 Local Services

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8080 |
| Keycloak | http://localhost:9090 |
| Adminer | http://localhost:8888 |
| PostgreSQL | localhost:5432 |

## ⚠️ Development & Security Notes

This project is configured for local development and should not be deployed to production without additional security and infrastructure work.

Before deployment:

- Replace all default credentials.
- Move secrets and passwords into environment variables.
- Configure secure database access.
- Review Keycloak security settings.
- Enable HTTPS.
- Add comprehensive input validation and automated tests.
- Review ticket verification and purchase workflows.

## 📌 Future Improvements

- Online payment integration.
- Event search and advanced filtering.
- Email confirmations and notifications.
- Ticket cancellation and refund workflows.
- Analytics dashboard for organizers.
- Automated testing and production deployment configuration.

## 📄 License

See the included `LICENSE` file for the applicable licensing terms.

## 👨‍💻 Author

**Moataz**

