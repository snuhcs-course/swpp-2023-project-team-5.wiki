## Service Name

I'm Pine Thank You

<img width="549" alt="pinelogo" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/33a8f109-9030-4d31-844d-146e0b629a2f">

## Team Members
 
 • Hunsung Kim 2018-10649

 • Taekmin Kim 2014-10056

 • Kaheun Lee 2018-19981

 • Hyunsoo Ko 2021-16683

 • Hyungseok Choi 2017-17935

## Abstract

I'm Pine Thank You" is a friendly app that offers a fun and new hobby to young people – growing pineapples! The app gives everyone a break from screen time and a chance to develop responsibility while taking care of a plant. It's a peaceful pastime that also lets you see how your friends are doing with their own pineapple plants.

The app is not just about growing a plant but about enjoying a fresh, new activity. While taking care of their pineapples, users can also enjoy the quiet time away from the busy digital world, focusing on something simple and relaxing. The friendly peek into friends' pineapple journeys adds a light touch of connection, making growing your pineapple not only a personal hobby but also a shared joy with friends. It's about balancing a calm personal hobby with a simple and enjoyable way to stay connected.

## Customer

**General Audience**

- Individuals who are looking for novel and calm hobbies to do with friends.
- Those who might need a break from constant screen time and are looking for more serene and mindful activities.

**Specific Target Audience**

- Young individuals who would like to share their gardening experiences with friends and family.
- Young individuals who enjoy activities that allow them to share experiences and updates with friends in a light and non-intrusive way.
- Users who are looking for activities that contribute to mental well-being and offer a break from fast-paced daily life.
- School or community groups that might use the app as a fun, interactive learning tool about plant growth and taking care of a living organism. This could be particularly engaging for projects related to biology or environmental science.

## Competitive Landscape
|                             | I'm Pine Thank You | Planta | Florish |
|-----------------------------|--------------------|--------|---------|
| Avatar Customization        | o                  | x      | o       |
| Daily Pineapple Diaries     | o                  | x      | o       |
| Predictive Disease Modeling | o                  | x      | x       |
| Social Networking Component | o                  | o      | x       |
| Push Notifications          | o                  | o      | o       |
| Weather Integration         | o                  | o      | o       |
| Friend Invite & Sharing     | o                  | o      | o       |


## Use Cases

### Use Case 1: Registering and Logging into the App

**Goal:**

- User wants to create an account and log into the app to access personalized features.

**Primary Actor:**

- New User

**Precondition:**

- App is installed and opened.

**Main Success Scenario:**

   1. User selects the option to create an account or log in.
   2. User provides necessary details and completes the registration/log-in process.
   3. User is navigated to the Home Screen.

**Extensions:**

   1a. Login/Registration credentials are incorrect or invalid.

    - User is prompted to try again or reset password.

### Use Case 2: Customizing Avatar and Farm on Home Screen

##Goal:

- User desires to personalize the appearance of their avatar and farm.

**Primary Actor:**

- User

**Main Success Scenario:**

   1. User navigates to the Home Screen.
   2. User taps on the edit button.
   3. User makes desired modifications to avatar and farm.
   4. User saves modifications.

**Extensions:**

   3a. Selected modification cannot be saved/applied.

   - User is notified and asked to try a different modification.

** Variations:**

   3b. User decides to cancel modifications.
    
   - No changes are saved, and user remains on Home Screen.

### Use Case 3: Utilizing Pineapple Disease Prediction Model

**Goal:**

- User wishes to predict the likelihood of diseases affecting their pineapple.

**Primary Actor:**

-  User

**Main Success Scenario:**

   1. User navigates to the Prediction Model screen.
   2. User inputs required data.
   3. System provides output indicating disease likelihood and preventative measures.

**Extensions:**
    2a. Input data is insufficient or incorrect.
    - User is prompted to review and correct data.

### Use Case 4: Adding, Viewing, and Interacting with Friends

**Goal:**

- User desires to connect with friends, view their farms, and interact with their content.

**Primary Actor:**

- User

**Main Success Scenario:**

   1. User navigates to the Friends screen.
   2. User adds friends via user ID and interacts with their content.

**Extensions:**

   2a. Friend cannot be found/added.

   - User is notified and suggested to verify user ID.

**Variations:**

   2b. User decides to remove a friend.

   - Friend is removed from the friend list.

### Use Case 5: Receiving and Interacting with Notifications

**Goal:**

- User wants to receive relevant push notifications and react appropriately.

**Primary Actor:**

- User

**Main Success Scenario:**

   1. User receives a push notification.
   2. User taps on notification and is redirected to the relevant screen/feature in the app.

**Extensions:**

   2a. Notification cannot redirect user due to an error.
    - User is informed about the error and asked to navigate manually.

**Variations:**

   2b. User decides to disable specific notifications.
    - User will no longer receive this type of notification.

## User Stories

### 1. Login & Onboarding

**User Story:**

- As a new user, I want to sign up and log in, so that I can have personalized access to the app.

**Acceptance Criteria:**

- Given I have entered valid sign-up information, When I attempt to create a new account, Then my account is created, and I am logged into the app.

**User Story:**

- As a new user, I want to go through a tutorial after logging in for the first time, so that I can understand how to use the app to grow my pineapple.

**Acceptance Criteria:**

- Given it is my first time logging in, When I access the app, Then I am presented with a tutorial explaining key features.

### 2. Home Screen & Avatar Customization

**User Story:**

- As a user, I want to see and customize my pineapple avatar and farm, so that I can create a personalized and engaging environment.

**Acceptance Criteria:**

- Given I am on the home screen, When I tap the edit button, Then I can modify elements of my avatar and farm.

### 3. Pineapple Diary with Automated and Manual Weather Data Entry

**User Story:**

- As a user, I want the app to automatically fetch and populate the current weather data when I'm writing a new diary entry, so that I can log environmental conditions effortlessly.

**Acceptance Criteria:**

- Given I am creating a new diary entry, When I access the entry screen, Then the weather data fields are automatically filled with the current local weather data.

**User Story:**

- As a user, I want to be able to manually input or edit the environmental data, so that I can ensure accuracy and personalization of the data.

**Acceptance Criteria:**

- Given I am in the diary entry screen with auto-filled weather data, When I choose to edit the environmental data, Then I can modify the values before saving the entry.

### 4. Prediction Model

**User Story:**

- As a user, I want to access a prediction model for pineapple diseases, so that I can understand and potentially mitigate risks to my pineapple's health.

**Acceptance Criteria:**

- Given I have entered all necessary input data for the model, When I submit the data, Then I receive an output indicating the likelihood of disease and any recommended preventive actions.

### 5. Friends Feature & Interactivity

**User Story:**

- As a user, I want to add friends, view their farms, and interact with their entries, so that I can share and engage with their pineapple-growing experiences.

**Acceptance Criteria:**

- Given I have entered a friend's user ID, When I send a friend request, Then upon acceptance, we become connected, and I can view and interact with their content.

### 6. Notifications

**User Story:**

- As a user, I want to receive relevant push notifications, so that I stay informed and engaged with timely activities in the app.

**Acceptance Criteria:**

- Given an event triggering a notification has occurred (e.g., friend request, watering reminder), When I am not actively using the app, Then I receive a push notification alerting me of the event.

## Non-Functional Requirements

   1. **Usability:**
     - The app should feature an intuitive, user-friendly interface to ensure it is accessible to users without a deep technical background or specialized knowledge in plant cultivation.
     - Tutorials should be easy to understand, visually engaging, and provide clear, step-by-step instructions for users.
   2. **Performance:**
     - The app should load within 3 seconds to provide a smooth user experience.
     - The prediction model should return results in a reasonable time frame, let's say within 5 seconds, to keep users engaged.
   3. **Scalability**
     - The app should support up to 10,000 concurrent users at launch, allowing room for initial growth without compromising performance. 
   4. **Compatibility:**
     - The app should be compatible with the latest three versions of Android OS to accommodate a majority of users while considering the    rapid updates of mobile OS.

## Wireframe

<img width="465" alt="wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/8be77df7-db59-4be8-90d8-5912cc8ef184">