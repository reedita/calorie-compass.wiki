<html>
<body>
<!--StartFragment--><h1><span>API Documentation</span></h1><h2><span>1. Introduction</span></h2><p><span>Calorie Compass uses an HTTP API implemented with Express.js. The frontend communicates with the backend to authenticate users, manage profiles, recognize food images, save diary entries, record activities, and manage weight history.</span></p><p><span>API requests and responses use JSON where applicable. Food recognition requests include an uploaded image.</span></p><h2><span>2. Authentication</span></h2><p><span>Protected endpoints require valid authentication through the application's JWT-based authentication mechanism.</span></p><p><span>Authentication-related endpoints include registration, email verification, login, and password recovery.</span></p><h2><span>3. Authentication and Account Endpoints</span></h2>
Method | Endpoint | Purpose
-- | -- | --
POST | /api/auth/register | Register account and send verification code
POST | /api/auth/verify-email | Verify email with code
POST | /api/auth/resend-verification | Resend verification code
POST | /api/auth/login | Authenticate and return JWT
POST | /api/auth/forgot-password | Send password-reset code
POST | /api/auth/verify-reset-code | Verify password-reset code
POST | /api/auth/reset-password | Set a new password

<p><span>Editing existing weight records is not implemented.</span></p><h2><span>9. API Security</span></h2><ul><li><p><span>JWT authentication for protected operations.</span></p></li><li><p><span>Input validation.</span></p></li><li><p><span>Parameterized database queries.</span></p></li><li><p><span>User-specific record access.</span></p></li><li><p><span>Rate limiting on sensitive endpoints.</span></p></li><li><p><span>Image type and size restrictions.</span></p></li><li><p><span>Environment variables for secrets.</span></p></li></ul><h2><span>10. Error Handling</span></h2><p><span>The backend validates requests and returns responses for unsuccessful operations. The frontend should display appropriate messages when validation, authentication, database operations, or external-service requests fail.</span></p><h2><span>11. API Maintenance</span></h2><p><span>Endpoint behavior, payload field names, response formats, and validation rules should be checked against the current implementation in </span><code><span>server/server.js</span></code><span> before making backend changes.</span></p><!--EndFragment-->
</body>
</html>