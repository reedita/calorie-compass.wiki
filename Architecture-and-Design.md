## 1. Architecture Overview

Calorie Compass follows a three-tier client-server layered web architecture.

The system consists of a presentation tier, application tier, and data tier, supported by external services for food recognition and email delivery.

The application is deployed through Vercel.

## 2. Architecture Layers

### 2.1 Presentation Tier

The presentation tier is the browser-based frontend.

Technologies:
- HTML
- CSS
- JavaScript

Responsibilities:
- Display the user interface.
- Collect user input.
- Perform client-side validation.
- Handle navigation and interaction.
- Upload food images.
- Display recognition results.
- Allow users to modify food and portion information.
- Display calorie calculations.
- Display food diary, activity, and weight records.
- Communicate with the backend API.
- Display errors, notifications, and operation results.

Main files:

- `html/index.html` — page structure and interface elements.
- `css/style.css` — styling and layout.
- `js/app.js` — frontend behavior, event handling, API communication, and dynamic updates.

### 2.2 Application Tier

The application tier uses Node.js and Express.js.

Responsibilities:
- Registration and email verification.
- Authentication and login.
- Password recovery.
- Profile retrieval and updates.
- Image upload validation.
- Food recognition requests to Gemini.
- Food diary management.
- Calorie summary retrieval.
- Activity and weight record management.
- Request validation.
- Rate limiting.
- Database communication.
- Returning JSON responses.

Main file:

- `server/server.js`

### 2.3 Data Tier

The data tier uses PostgreSQL hosted on Supabase.

Responsibilities:
- Persistent storage of user accounts.
- Storage of profile information.
- Storage of authentication codes and reset sessions.
- Food diary storage.
- Activity records.
- Weight history.

Main files:

- `database/schema.sql` — database schema.
- `server/db.js` — PostgreSQL connection pool and database adapter.

### 2.4 External Services

**Google Gemini API**

Used for AI-assisted food photo recognition.

**SMTP Email Service**

Used through Nodemailer to send verification and password-reset emails.

## 3. Request Flow

1. The user interacts with the browser frontend.
2. Frontend JavaScript sends an HTTP request.
3. Express receives the request.
4. Authentication and validation are performed where required.
5. Application logic executes.
6. The backend accesses Supabase PostgreSQL or an external service if needed.
7. The backend returns a response.
8. The frontend updates the interface.

## 4. Deployment Architecture

The application is deployed on Vercel.

The browser communicates with the Express backend. The backend handles database access and external service communication.

The frontend files in `html/`, `css/`, and `js/` are also mirrored under `public/` for deployment-related static serving.

## 5. Architectural Pattern

The application is not a strict MVC implementation.

There are no dedicated Model classes or separate Controller modules. Route handlers, validation, business rules, and SQL queries are located together in the backend file. Frontend rendering and event handling are also combined within the frontend JavaScript.

The architecture is described more accurately as a layered client-server web architecture with an informal MVC-style mapping.

## 6. Architectural Benefits

- Simple enough for a small beginner development team.
- Clear separation between browser, backend, and database responsibilities.
- Uses JavaScript across the frontend and backend.
- Allows external services to be accessed from backend code.
- Supports incremental feature development.

## 7. Architectural Limitations

- The backend file contains many responsibilities in one module.
- Route handling, validation, business logic, and SQL are not separated into dedicated modules.
- Frontend event handling and rendering are combined.
- The system could benefit from further modularization.
