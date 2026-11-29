## Introduction

This page describes the primary user goals of Calorie Compass using the user-story format. Each story includes acceptance criteria describing the expected system behavior.

## US-01: User Registration and Account Management

**As a new user,** I want to create an account and verify my email, **so that** I can securely access my personal calorie-tracking information.

**Acceptance Criteria**
- The system accepts valid registration information.
- The system validates submitted fields.
- A verification code is sent to the user's email.
- The user can verify their email.
- The user can sign in after completing verification.
- The system rejects invalid or unverified login attempts.

## US-02: Profile Management and Daily Calorie Goal

**As a user,** I want to provide and update my profile information, **so that** my calorie target can be personalized.

**Acceptance Criteria**
- I can enter profile information such as age, height, weight, activity level, and goal.
- The system validates profile values.
- The profile is saved to my account.
- The system calculates or displays a daily calorie target based on the available profile information.

## US-03: Food Photo Recognition

**As a user,** I want to submit a photograph of my food, **so that** the system can suggest the food items shown in the image.

**Acceptance Criteria**
- I can upload a supported food image.
- The system validates the image format and file size.
- The image is sent for AI-based recognition.
- The system displays the recognition result.
- If recognition fails, the system displays an error instead of falsely claiming success.

## US-04: Food Confirmation and Calorie Estimation

**As a user,** I want to review and edit recognized food information and portion sizes, **so that** the calorie estimate better reflects the meal I consumed.

**Acceptance Criteria**
- Recognized food information is displayed for review.
- I can correct the food name.
- I can adjust the portion size.
- The calorie estimate is updated using the confirmed information.
- I can confirm the information before saving it.

## US-05: Food Diary Management

**As a user,** I want to save, view, update, and delete food diary entries, **so that** I can keep a record of my daily meals.

**Acceptance Criteria**
- I can add food entries.
- I can view my saved food entries.
- I can update existing entries.
- I can delete entries.
- Entries include relevant food, portion, calorie, meal, and date information.
- My records are associated with my account.

## US-06: Daily Calorie Dashboard

**As a user,** I want to see my daily calorie intake and calorie target, **so that** I can monitor my food consumption throughout the day.

**Acceptance Criteria**
- The system displays the daily calorie summary.
- The summary is based on saved food entries.
- The dashboard displays the applicable calorie target.
- The summary reflects relevant changes to food diary records.

## US-07: Physical Activity Tracking

**As a user,** I want to record my physical activities and their durations, **so that** I can monitor my activity and estimated calorie expenditure.

**Acceptance Criteria**
- I can select or enter a supported activity.
- I can provide the activity duration.
- The system validates the activity information.
- The system calculates estimated calories burned.
- I can save and view activity records.
- I can delete activity records.

**Current limitation:** Editing an existing activity entry is not implemented.

## US-08: Exercise Suggestions and Fitness Tips

**As a user,** I want to view exercise suggestions and fitness tips, **so that** I can discover activities that may support my fitness goals.

**Acceptance Criteria**
- Exercise suggestions are available from the activity screen.
- The suggestions provide relevant exercise information.
- Instructions or precautions are included where appropriate.
- Suggestions do not guarantee health outcomes.

## US-09: Weight Tracking

**As a user,** I want to record and view my weight history, **so that** I can monitor changes in my weight over time.

**Acceptance Criteria**
- I can enter a weight measurement.
- The system validates the measurement.
- I can save a weight entry.
- I can view my saved weight history and progress.
- I can delete a weight entry.

**Current limitation:** Editing an existing weight entry is not implemented.

## US-10: Password Recovery

**As a user,** I want to recover my account when I forget my password, **so that** I can regain access without creating another account.

**Acceptance Criteria**
- I can request a password-reset code.
- The system sends the code to the registered email address.
- I can submit the code for verification.
- I can set a new password after successful verification.
- Reset codes and reset sessions expire and cannot be reused indefinitely.
