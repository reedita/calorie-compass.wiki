## 1. Introduction

This guide describes how to prepare a local development environment for Calorie Compass.

## 2. Prerequisites

Install the following software:

- Node.js and npm
- Git
- A code editor such as Visual Studio Code
- Access to the Calorie Compass GitHub repository
- Configured Supabase database access
- Required external service credentials for Gemini and email functionality

## 3. Clone the Repository

Clone the project repository:

```bash
git clone https://github.com/reedita/calorie-compass.git
```

Navigate into the project directory:

```bash
cd calorie-compass
```

## 4. Install Dependencies

Install the required project dependencies:

```bash
npm install
```

## 5. Environment Configuration

The application uses environment variables for sensitive configuration and external service credentials.

Create and configure the local environment file using the project's provided environment-variable setup or the variable names referenced in the backend code.

Configuration is required for the applicable services:

- Supabase PostgreSQL connection.
- Google Gemini API.
- SMTP email service.
- Authentication configuration.

Do not commit `.env` files, passwords, API keys, or private connection strings.

## 6. Database Setup

1. Open the Supabase project.
2. Confirm that the PostgreSQL database is accessible.
3. Review `database/schema.sql`.
4. Ensure the required tables and schema are initialized.
5. Verify that the backend has the required database connection configuration.

## 7. Run the Application Locally

Use the project's configured npm development command:

```bash
npm run dev
```

If the development script is unavailable, use the configured start command:

```bash
npm start
```

The application should start using the configured local port.

## 8. Verify the Application

After starting the server:

- Open the application in a browser.
- Confirm the frontend loads.
- Confirm the backend responds.
- Verify the database connection.
- Test registration and email verification.
- Test food recognition with a supported image.
- Test food diary operations.
- Test activity tracking.
- Test weight tracking.

## 9. Troubleshooting

### Database Connection Failure
Verify the Supabase connection configuration, credentials, and database availability.

### Email Failure
Check the SMTP configuration and email-service credentials.

### Food Recognition Failure
Check the Gemini API configuration, internet connection, image format, and file size.

### Dependency Errors
Run `npm install` and verify that Node.js is installed correctly.

### Port Conflicts
Check whether another application is using the configured local port.

## 10. Development Notes

- Never commit credentials or `.env` files.
- Work on a feature branch rather than directly on `main`.
- Test changes before opening a pull request.
- Review existing code before changing shared files.
- Keep documentation updated when implementation changes.
