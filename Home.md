# Calorie Compass — Project Wiki

## Welcome

This Wiki documents the requirements, design, implementation, development workflow, and testing of Calorie Compass.

Calorie Compass is an academic web application intended to help users estimate their calorie intake, record meals and physical activities, and monitor personal progress.

## Project Objectives

- Support food identification from photographs, with user confirmation.
- Estimate calorie intake using recognized food information and user-adjustable portions.
- Maintain a personal food diary and daily calorie summary.
- Estimate daily calorie targets using relevant profile information.
- Record physical activity and weight history.
- Present progress through understandable summaries and charts.
- Protect user records and communicate estimation limitations.

## Project Scope

The application supports personal calorie tracking through food photo recognition, user-adjustable food information, calorie logging, activity tracking, and weight monitoring.

Precise food-weight measurement from a single photograph, medical diagnosis, and professional medical recommendations are outside the project's scope.

## Project Documentation

- **Requirements:** See the Software Requirements Specification (SRS).
- **System design:** See the use case, state, and data-flow diagrams and associated narratives.
- **Architecture:** See the Architecture and Design page.
- **Database:** See the Database Design page for the PostgreSQL schema and data relationships.
- **Development:** See the Development Setup and Coding Guidelines pages.
- **Testing:** See the Testing Guide for test procedures, results, and known limitations.
- **User stories:** See the User Stories page for user goals and acceptance criteria.
- **Progress:** See the Trello development board.

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js and Express
- **Database:** Supabase PostgreSQL
- **Food recognition and calorie estimation:** Google Gemini API
- **Email services:** SMTP / Nodemailer
- **Version control and code review:** Git and GitHub
- **Deployment:** Vercel

## Development Rules

1. Assign work through Trello.
2. Discuss implementation decisions in Discord.
3. Create a feature branch for each substantial task.
4. Commit changes with clear messages.
5. Open a pull request for shared code changes.
6. Request a teammate's review before merging feature work.
7. Test changes and update relevant documentation.
8. Never commit credentials or API keys.

## Important Limitations

Food recognition, portion estimation, calorie values, daily calorie targets, and exercise-burn estimates are approximate. Food results may require manual correction. The application is intended for educational and general wellness use, not as a substitute for professional medical guidance.

Some features may have implementation or testing limitations. Refer to the Features and Limitations and Testing Guide pages for details.

## Project Status

The core application has been implemented and the project has undergone integration and database migration to Supabase PostgreSQL. Documentation, testing, and final verification reflect the team's completed work and remaining limitations.
