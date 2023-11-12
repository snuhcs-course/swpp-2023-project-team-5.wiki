## Document History

+ [Version 1.0](https://github.com/snuhcs-course/swpp-2023-project-team-5/wiki/Requirements-and-Specifications/91236a9a4b69bfccb953218905b001addee6e916)
+ [Version 1.1](https://github.com/snuhcs-course/swpp-2023-project-team-5/wiki/Requirements-and-Specifications/2750578d929703f75d6d2f7202097893ab587e09)
   * Make use case more specific.
   * Update user story so that each feature has a singular, focused user story and that the accompanying acceptance criteria are detailed and specific.
   * Modify the wireframe to highlight the directional flow between screens, ensuring the user's journey through the application is intuitive and clear.
+ Version 1.2
   * Slightly edited the format of this document
+ Version 1.3 (Latest)
   * Revised user stories

## Service Name

I'm Pine Thank You

<img width="549" alt="pinelogo" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/33a8f109-9030-4d31-844d-146e0b629a2f">

## Team Members
 
- Hunsung Kim 2018-10649

- Taekmin Kim 2014-10056

- Kaheun Lee 2018-19981

- Hyunsoo Ko 2021-16683

- Hyungseok Choi 2017-17935

## Abstract

I'm Pine Thank You" is a friendly app that offers a fun and new hobby to young people – **growing real pineapples**! The app gives everyone a break from screen time and a chance to develop responsibility while taking care of a plant. It's a peaceful pastime that also lets you see how your friends are doing with their own pineapple plants.

The app is not just about growing a plant but about enjoying a fresh, new activity. While taking care of their pineapples, users can also enjoy the quiet time away from the busy digital world, focusing on something simple and relaxing. The friendly peek into friends' pineapple journeys adds a light touch of connection, making growing your pineapple not only a personal hobby but also a shared joy with friends. 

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
| **Predictive Disease Modeling** | o              | x      | x       |
| Social Component            | o                  | o      | x       |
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
   1. User launches the app and is presented with the welcome screen.
   2. User selects the option to create a new account.
   3. User provides their email, sets a password, and agrees to terms and conditions.
   4. A confirmation email is sent to the provided email address.
   5. User confirms the registration via the email link.
   6. User returns to the app and logs in using the credentials.
   7. User is navigated to the Home Screen.

**Extensions:**
   1a. User tries to register with an email already in use - A message is displayed advising the user to log in or use a different email.
   7a. Login credentials are incorrect - User is prompted to try again or reset the password.

### Use Case 2: Customizing Avatar and Farm on Home Screen

**Goal:**
- User desires to personalize the appearance of their avatar and farm.

**Primary Actor:**
- User

**Main Success Scenario:**
   1. User navigates to the Home Screen.
   2. User taps on the "Edit Profile" button.
   3. User selects "Customize Avatar" from the dropdown menu.
   4. User chooses new attire, hairstyles, and colors for the avatar.
   5. User then selects "Customize Farm" and adjusts the layout, structures, and crops.
   6. User reviews the changes and taps "Save".

**Extensions:**
   6a. A system error prevents saving - A message informs the user to try again later.

**Variations:**
   6b. User taps "Cancel" - All modifications are discarded, and user remains on Home Screen.

### Use Case 3: Utilizing Pineapple Disease Prediction Model

**Goal:**
- User wishes to predict the likelihood of diseases affecting their pineapple.

**Primary Actor:**
-  User

**Main Success Scenario:**
   1. User navigates to the "Disease Prediction" section.
   2. User inputs details like soil type, water level, and recent weather conditions.
   3. System processes the data and provides a detailed report indicating potential diseases, their likelihood, and recommended preventive actions.

**Extensions:**
   2a. User provides inconsistent or conflicting data - A message prompts them to review their inputs.

### Use Case 4: Adding, Viewing, and Interacting with Friends

**Goal:**
- User desires to connect with friends, view their farms, and interact with their content.

**Primary Actor:**
- User

**Main Success Scenario:**
   1. User navigates to the "Friends" tab.
   2. User taps "Add Friend" and inputs their friend's unique user ID.
   3. A friend request is sent. Once accepted, the friend's farm and posts appear in the user's feed.
   4. User views and interacts (likes, comments) with their friend's content.

**Extensions:**
   2a. The provided user ID is invalid or nonexistent - A message informs the user to verify the user ID.

**Variations:**
   4b. User chooses to unfollow a friend - Friend's content no longer appears in the user's feed.

### Use Case 5: Receiving and Interacting with Notifications

**Goal:**
- User wants to receive relevant push notifications and react appropriately.

**Primary Actor:**
- User

**Main Success Scenario:**
   1. A friend interacts with the user's post or a task in the app is due.
   2. User receives a notification with a brief description of the event.
   3. User taps on the notification and is taken to the relevant section or feature in the app.

**Extensions:**
   3a. Due to a system glitch, tapping the notification doesn't redirect the user - A message suggests navigating manually.

**Variations:**
   3b. User navigates to "Settings" and opts out of certain notification types.

## User Stories
### 1. Login, Sign-up, and Onboarding Tutorial

**User Story:**

As a new user, I want to sign up, log in, and be guided through a tutorial so I can understand how to grow pineapples and make an account of my pineapple plant.

**Acceptance Criteria**

1.	Given I am on the sign-up page, I must be required to input all the fields: username, email (in the correct format), password, and password confirmation.
2.	Given I am on the sign-up page, when I input an email that is already registered, I should receive an error message indicating that the email is already taken.
3.	Given I am on the sign-up page, I should ensure that the passwords I enter are longer than 6 characters and that the password and confirmation match.
4.	Given I am on the login page, I must be required to input all the fields: username, email, password and password confirmation.

### 2. Tutorial and Home Page
**User Story:**

As a user, I want to have a seamless onboarding experience when I first sign up for the app, which includes a tutorial and a personalized pineapple plant profile. Additionally, I want to be able to choose an avatar for a fun and personalized touch.

**Acceptance Criteria:**
1.	Given it's my first time logging in after signing up, when I access the app, I should be directed to the tutorial page, which provides a brief summary of how to grow pineapples.
2.	Given it's my first time logging in after signing up, after completing the tutorial, I should be prompted to input pineapple data to create a new pineapple plant.
3.	Given it's my first time logging in after signing up, I should be required to choose among 5 different avatars for a cute and personal experience.
4.	Given it's my first time logging in after signing up, on the "make plant page," I should be required to input plant name, plant height, and a picture of my plant to create my own pineapple plant.
5.	Given I revisit the app, I shouldn't be shown the tutorial again and go right to Home page.
6.	Given I am at home page, I should be able to see information about my pineapple and its picture and avatar.

### 3. Diary Entries
**User Story:**

As a user, I want to have the ability to create, read, update, and delete diary entries with various features for enhanced functionality and privacy control.

**Acceptance Criteria:**

1.	Given I am using the app, I should be able to create new diary entries.
2.	Given I am reviewing my diary entries, I should have the ability to update and edit existing entries.
3.	Given I am reviewing my diary entries, I should be able to delete entries I no longer wish to keep.
4.	Given I am creating a new diary entry, I should be prompted to fill in all required fields, ensuring that no fields are left empty.
5.	Given I am creating a new diary entry, I should have the option to attach photos to my entry, providing a visual element to my diary.
6.	Given I am creating a new diary entry, I should have the ability to choose a category that represents the topic or theme of my diary.
7.	Given I am creating a new diary entry, I should be able to select whether the diary entry is private or public. Private entries should not be visible to friends or other users unless specified otherwise.

### 4. Accessing the Pineapple Disease Prediction Model
**User Story:**

As a user, I want a prediction model to understand and counteract the fruitlet core rot (fcr) diseases affecting my pineapple.

**Acceptance Criteria:**

1. Given I'm about to use the prediction model, when I haven't entered all necessary data, then the missing information is fetched from the current weather data by default.
2. Given I receive a disease likelihood result, when the risk is above a certain threshold, then I am provided with tips on treating or preventing that disease.

 
### 5. Adding and Interacting with Friends
**User Story:**

As a user, I want to connect with friends, see their pineapples, and engage with their diaries to share our pineapple cultivation experiences.

**Acceptance Criteria:**

1. Given I've sent a friend request, when the request is pending, then I can see the status as "Awaiting Confirmation".
2. Given I receive a friend request, when I click on it, then I have the options to accept, decline, or block the requester.
3. Given I am viewing a friend's farm, when I tap on their pineapple, then I see a summary of their recent activity and achievements.

## Non-Functional Requirements

   1. **Usability:**
    - The app should feature an intuitive, user-friendly interface to ensure it is accessible to users without a deep technical background or specialized knowledge in plant cultivation
    - Tutorials should be easy to understand, visually engaging, and provide clear, step-by-step instructions for users

   2. **Performance:**
    - The app should load within 5 seconds to provide a smooth user experience
    - The prediction model should return results in at leat 10 seconds

   3. **Scalability**
    - The app should support up to 10,000 concurrent users at launch, allowing room for initial growth without compromising performance. 
   
   4. **Compatibility:**
    - The app should be compatible with at least the latest three versions of Android OS to accommodate a majority of users while considering the rapid updates of mobile OS.

## Wireframe
<img width="468" alt="wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/00a27408-3f16-4572-884c-fa4bef0f3778">
