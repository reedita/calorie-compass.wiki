## 1. Introduction

This page summarizes the functional and non-functional requirements of Calorie Compass. The Software Requirements Specification (SRS) is the authoritative source for the complete requirement wording.

ID | Requirement | Status
-- | -- | --
FR-01 | Registration and profile management | Implemented
FR-02 | Food photo submission | Implemented
FR-03 | Food confirmation and portion selection | Implemented
FR-04 | Calorie estimation | Implemented
FR-05 | Personalized daily calorie goal | Implemented
FR-06 | Food diary management | Implemented
FR-07 | Daily calorie dashboard | Implemented
FR-08 | Physical activity tracking | Partially implemented
FR-09 | Exercise suggestions and fitness tips | Implemented on activity screen
FR-10 | Weight and progress tracking | Partially implemented

## 3. Functional Requirement Details

FR-01 — Registration and Profile

The system supports user account registration, sign-in, profile information, email verification, and password recovery.

FR-02 — Food Photo Submission

The system allows users to submit supported photographs of food for recognition.

FR-03 — Food Confirmation and Portion Selection

The system allows users to review and correct food recognition results and adjust portion information.

FR-04 — Calorie Estimation

The system estimates calories using food information and portion weight. Calorie values are estimates, not verified nutrition facts.

FR-05 — Personalized Daily Calorie Goal

The system stores profile and goal information and provides a personalized daily calorie target.

FR-06 — Food Diary Management

Users can add, view, edit, and delete food diary entries.

FR-07 — Daily Calorie Dashboard

The system provides a daily calorie summary based on food diary records.

FR-08 — Physical Activity Tracking

Users can record, view, and delete physical activity entries. Editing an existing activity entry is not implemented.

FR-09 — Exercise Suggestions and Fitness Tips

Exercise suggestions and fitness tips are displayed on the activity screen. This feature does not have a separate API endpoint.

FR-10 — Weight and Progress Tracking

Users can record, view, and delete weight entries. Editing an existing weight entry is not implemented.

## 4. Non-Functional Requirements

The project addresses the following non-functional concerns:

Security: Password hashing, JWT authentication, input validation, and protection of sensitive configuration.

Usability: Clear screens, feedback, validation, and understandable user interactions.

Reliability: Error handling for failed requests, database operations, and external services.

Performance: Responsiveness requirements defined in the SRS.

Compatibility: Browser and device compatibility considerations.

Maintainability: Coding standards, documentation, and version control.

Data consistency: Consistent calculations and summaries based on saved records.

Privacy: User records should be accessible only through appropriate authenticated operations.

## 5. Requirement Implementation Notes

The project implements the main food logging and calorie-tracking workflow. Activity tracking and weight tracking are partially implemented because existing entries cannot be edited.

The complete requirement descriptions, priorities, constraints, and formal implementation-status table are available in the SRS and final report.