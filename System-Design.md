## 1. Introduction

The system design describes the main user interactions, workflows, system states, and data flows of Calorie Compass. It translates the functional requirements into the application's implemented behavior.

## 2. Main Use Cases

Calorie Compass has five main use cases:

1. User Registration and Profile Management
2. Food Recognition, Confirmation, and Calorie Estimation
3. Food Diary and Daily Summary
4. Physical Activity Tracking and Exercise Suggestions
5. Weight and Progress Tracking

## 3. Use Case Summary

### UC-01: User Registration and Profile Management
Users register or sign in, verify their email, provide profile information, and manage their account settings.

### UC-02: Food Recognition, Confirmation, and Calorie Estimation
Users submit food photographs, review recognized food items, adjust portions and food details, and confirm the estimated calories.

### UC-03: Food Diary and Daily Summary
Users add, view, update, and delete food diary entries and view calorie summaries.

### UC-04: Physical Activity Tracking and Exercise Suggestions
Users record activities and duration, view estimated calorie expenditure, and access exercise suggestions.

### UC-05: Weight and Progress Tracking
Users add weight measurements and view historical progress.

## 4. Main System Workflows

### 4.1 Account Workflow
1. User opens the application.
2. User registers or signs in.
3. Registration information is validated.
<img width="802" height="427" alt="DFD drawio" src="https://github.com/user-attachments/assets/3257f550-b345-4a2a-bc7f-bf37c97a77f6" />

4. Email verification is completed when required.
5. The user accesses their profile and application features.

### 4.2 Food Recognition Workflow
1. User selects or captures a food photograph.
2. The system validates the image.
3. The backend sends the image to the Gemini service.
4. Recognition results are returned.
5. The user reviews and corrects food information.
6. The user confirms portion details.
7. Calories are estimated.
8. The user saves the food entry.

### 4.3 Food Diary Workflow
1. User opens the food diary.
2. The system retrieves the user's saved records.
3. The user adds, edits, or deletes food entries.
4. The daily summary is updated to reflect the applicable saved records.

### 4.4 Activity Workflow
1. User opens the activity screen.
2. User selects or enters an activity.
3. User enters the duration.
4. The system estimates calories burned.
5. The activity is saved and displayed in the activity history.

### 4.5 Weight Workflow
1. User opens the progress section.
2. User enters a weight measurement.
3. The system validates and saves the entry.
4. The system displays the available historical weight records and progress.

## 5. State Diagrams

The state diagrams documented in the final report model the application's major workflows and objects.

The documented diagrams include:

- Food photograph processing.
- Food entry.
- Activity entry.
- Weight entry.
- User account.

These diagrams describe state transitions, validation, successful operations, failures, and recovery paths.

## 6. Data Flow Diagram

The context-level DFD represents Calorie Compass as the main process.
<img width="567" height="867" alt="934047570_2170369607186581_4988488635360855803_n" src="https://github.com/user-attachments/assets/53be6101-59fc-41a4-a16c-3b3792396762" />
<img width="642" height="1062" alt="State-Diagram-food-diary drawio" src="https://github.com/user-attachments/assets/efd65202-9177-49bd-8934-f7b0057042ee" />


### External Entity: User
Provides account/profile information, food photographs, meal confirmations, activity details, weight entries, and requests for summaries.

### External Entity: Food Recognition Solution
Receives image-recognition requests and returns detected food items or unsuccessful-recognition results.

### External Entity: Nutrition Data Source
This entity appears in the original design documentation. However, the final implementation does not include a separate nutrition database, and calorie estimation uses the implemented food information and calculation process instead.

## 7. Design Artifacts

The formal diagrams and detailed use case narratives are documented in the Software Design Specification and final report. The diagrams should be added to this Wiki page as images when available.
