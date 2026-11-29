## 1. Introduction

Calorie Compass uses PostgreSQL hosted through Supabase as its relational database management system.

The database stores user accounts, profile information, authentication records, food diary entries, physical activities, weight measurements, and password-reset sessions.

## 2. Database Technology

Database engine: PostgreSQL

Hosting: Supabase

Database client: pg

Connection handling: PostgreSQL connection pool

Schema file: database/schema.sql

Database adapter: server/db.js

## 3. Database Tables

3.1 users

Stores user account information, password hashes, profile information, goals, and unit preferences.

3.2 auth_codes

Stores hashed verification and password-reset codes, their purposes, expiration times, and usage status.

3.3 food_entries

Stores food diary entries, including:

User ID

Food name

Meal type

Portion in grams

Calorie value

Entry date

Optional image path

Creation timestamp

3.4 activity_entries

Stores physical activity information, including activity names, durations, and estimated calories burned.

3.5 weight_entries

Stores weight measurements, notes, and timestamps.

3.6 password_reset_sessions

Stores password-reset session identifiers, associated email, expiration time, and usage status.

## 4. Relationships

The users table is the primary account entity.

Food, activity, and weight records are associated with users through user_id foreign keys.

Dependent tracking records use ON DELETE CASCADE, meaning deleting a user removes the associated dependent records.

Primary keys use PostgreSQL identity columns.

## 5. Data Integrity

The database and backend support data consistency through:

Primary keys.

Foreign key relationships.

Required fields.

Input validation.

User-scoped data access.

Parameterized queries.

Consistent record retrieval and summaries.

## 6. Database Files

File | Purpose
-- | --
database/schema.sql | Database table definitions
server/db.js | PostgreSQL connection and adapter
server/server.js | Database initialization and application queries

## 7. Database Configuration

Database connection details are supplied through environment configuration rather than being hardcoded in source files.

Sensitive connection credentials must not be committed to the GitHub repository.

## 8. Entity Relationship Diagram

The ER diagram in the final report illustrates the relationship between the users table and the user's food, activity, and weight records, as well as the authentication and reset-related tables.
<img width="1950" height="1070" alt="supabase-schema-tykhvryvftpbhvzokpuv" src="https://github.com/user-attachments/assets/ac87b4e0-5241-4f8e-b52c-5a0c8051b311" />
