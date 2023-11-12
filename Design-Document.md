This is a design document for an Android app 'I'm pine thank you'

# Document History

+ [Version 1.0](https://github.com/snuhcs-course/swpp-2023-project-team-5/wiki/Design-Document/8ddfbc51a6193516f68f019e7b318a6b67e0cf40) 
+ [Version 1.1](https://github.com/snuhcs-course/swpp-2023-project-team-5/wiki/Design-Document/0ab89afae8721bbba098c99c8463cfbdfa520ed7)  
   * Update user story in acceptance test so that each feature has a singular, focused user story and that the accompanying acceptance criteria are detailed and specific.
   * Revise the current class diagram to enhance its logical structure and improve visual clarity.
   * Modify the wireframe to highlight the directional flow between screens, ensuring the user's journey through the application is intuitive and clear.
   * Minor changes in machine learning model and testing strategy
+ Version 1.2
   * Edit system architecture with a newly adapted architecture (Firebase for Authserver and model serve from the client )
   * Include details on prediction model testing (error metrics used, performance testing)
   * Slightly revised the testing framework
+ Version 1.3 (Latest)
   * Revised user stories



# System Design

## System Architecture
![Service Architecture drawio (1)](https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/63243692/e71d766e-9605-45c8-8945-3c3281129cba)



## Class Diagram
![imPine_class](https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/63243692/eaa8cdf0-8333-4dfc-903b-ad597cbff3af)


### Android/ Java Frontend

**1. User Class**

- **Attributes:** 
  - `userId: Integer`
  - `username: String`
  - `password: String`
  - `email: String`
- **Methods:** 
  - `login()`
  - `logout()`
  - `register()`
  - `editProfile()`

**2. Avatar Class**

- **Attributes:** 
  - `avatarId: Integer`
  - `userId: Integer`
  - `customizationDetails: String`
- **Methods:** 
  - `customizeAvatar()`

**3. Farm Class**

- **Attributes:** 
  - `farmId: Integer`
  - `userId: Integer`
  - `pineappleStatus: String`
- **Methods:** 
  - `updateStatus()`
  - `customizeFarm()`

**4. Diary Class**

- **Attributes:** 
  - `entryId: Integer`
  - `userId: Integer`
  - `weatherData: String`
  - `entryText: String`
  - `date: Date`
- **Methods:** 
  - `createEntry()`
  - `editEntry()`
  - `deleteEntry()`

### Django/ Python Backend

**1. UserModel**

- **Attributes:** 
  - `userId: Integer`
  - `username: String`
  - `password: String`
  - `email: String`
- **Methods:** 
  - `createUser()`
  - `deleteUser()`
  - `updateUser()`
  - `retrieveUser()`

**2. FriendModel**

- **Attributes:** 
  - `userId: Integer`
  - `friendId: Integer`
- **Methods:** 
  - `addFriend()`
  - `removeFriend()`

**3. NotificationModel**

- **Attributes:** 
  - `notificationId: Integer`
  - `userId: Integer`
  - `message: String`
  - `timestamp: DateTime`
- **Methods:** 
  - `sendNotification()`
  - `deleteNotification()`

_**Note: Class Diagram could change and will be noted on wiki when that's the case**_

## Data Model
![I'm_pine_thank_you-ER diagram](https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/63243692/5ec59446-ab35-4879-8988-b6d8121071eb)


## Implementation Detail

- **App**  
Android app 'I'm pine thank you' is developed with JAVA.

  ---
  Android API Version: 34  
  Java Version : 11  

  --- 

- **Server**  
The server used Django-Rest-Framework (DRF) to power rest-API server and it is hosted on an AWS EC2 instance, offering scalability and reliability.

- **Database**  
Data is securely stored in an AWS RDS MySQL database, seamlessly integrated with our server.

- **Machine Learning Model**  
   1. **Naive Data Analysis**
      - Utilizing linear regression to determine the approximate correlation between input and output.
      - Conducting correlation analysis to figure out the relationships among input variables.
   2. **Reducing Variable**
      - Applying the Granger-Causality test for variable reduction.
   3. **Stationarity**
      - Employing differencing methods to make data stationary for training.
   4. **Data Augmenting Methods**
      - Implementing data augmenting methods to increase the amount of training data and thus increase the accuracy of our prediction model.
   5. **Prediction Model**
      - Building prediction models by splitting data into train and test sets.
      - Utilizing the VAR mode and VARIMA model for predictions.
   6. **Model Accuracy Assessment**
      - Evaluating the accuracy of the prediction model through error metrics.
      - Checking for overfitting.


## API List

### User Group

| Endpoint           | HTTP Method | Description         | Request Parameters   | Response Status Codes               | Response Body         |
|--------------------|-------------|---------------------|----------------------|-------------------------------------|-----------------------|
| `/api/user/signin`| POST        | Signin              | id, name, email      | 201 Created<br>400 Bad Request      | User object           |
| `/api/user/{id}`  | GET         | Get a user by ID    |                      | 200 OK<br>400 Bad Request           | User object           |
| `/api/user`       | PUT         | Update a user       |                      | 200 OK<br>400 Bad Request           | Updated user object   |
| `/api/user`       | DELETE      | Delete a user       |                      | 204 No Content<br>404 Not Found     | N/A                   |


### Plant Group

| Endpoint                            | HTTP Method | Description                     | Request Parameters                              | Response Status Codes              | Response Body             |
|-------------------------------------|-------------|---------------------------------|-------------------------------------------------|------------------------------------|---------------------------|
| `/api/plant/user/{user_id}`        | GET         | Get a list of user's plants     |                                                 | 200 OK<br>404 Not Found            | List of plant objects     |
| `/api/plant/{plant_id}`            | GET         | Get a plant by ID               |                                                 | 200 OK<br>404 Not Found            | Plant object              |
| `/api/plant`                       | POST        | Create a new plant              | Plant data (JSON)                               | 201 Created<br>400 Bad Request     | Created plant object      |
| `/api/plant`                       | PUT         | Update a plant                  | plant_id <br> Plant data (JSON)                               | 200 OK<br>404 Not Found            | Updated plant object      |
| `/api/plant`                       | DELETE      | Delete a plant                  | plant_id                                        | 204 No Content<br>404 Not Found    | N/A                       |


### Post Group

| Endpoint                              | HTTP Method | Description                       | Request Parameters                          | Response Status Codes             | Response Body         |
|---------------------------------------|-------------|-----------------------------------|---------------------------------------------|-----------------------------------|-----------------------|
| `/api/posts/user/{user_id}`           | GET         | Get user's posts                  | User ID                                     | 200 OK<br>404 Not Found           | List of post objects  |
| `/api/posts/{post_id}`                | GET         | Get a post by ID                  | User ID, Post ID                            | 200 OK<br>404 Not Found           | Post object           |
| `/api/posts`                          | POST        | Create a new post                 | User ID (in request body), Post data (JSON) | 201 Created<br>400 Bad Request    | Created post object   |
| `/api/posts`                          | PUT         | Update a post                     | User ID, Post ID, Post data (JSON)          | 200 OK<br>404 Not Found           | Updated post object   |
| `/api/posts`                          | DELETE      | Delete a post                     | User ID, Post ID                            | 204 No Content<br>404 Not Found   | N/A                   |


### Follow Group

| Endpoint                            | HTTP Method | Description                                                           | Request Parameters                | Response Status Codes           | Response Body           |
|-------------------------------------|-------------|-----------------------------------------------------------------------|-----------------------------------|---------------------------------|-------------------------|
| `/api/follows/{user_id}`            | GET         | Get users the user is following<br>or<br>Get users following the user | User ID<br>Query Option (bool)    | 200 OK<br>404 Not Found         | List of users           |
| `/api/follows`                      | POST        | Follow a user                                                         | Target User ID                    | 201 Created<br>400 Bad Request  | Created follow object   |
| `/api/follows`                      | DELETE      | Unfollow a user                                                       | Target User ID                    | 204 No Content<br>404 Not Found | N/A                     |


### Disease Predict Group

| Endpoint              | HTTP Method | Description                  | Request Parameters                                                                                           | Response Status Codes      | Response Body             |
|-----------------------|-------------|------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------|---------------------------|
| `/api/disease`        | POST        | Calculate disease probability| Plant ID<br>humidity (float, optional)<br>temperature (float, optional)<br>last_watered_days (int, optional) | 200 OK, 400 Bad Request    | Probability of disease (%)|

# Frontend Design

### Log in/Sign up
<img width="1184" alt="login" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/0dba8961-7697-440e-8b84-0533fb317458">

**1. Log in Page**

- Log in (for the registered user only).
- If the user inputs the valid “id”, “password’ and clicks on “Login” button, the user is redirected to the home page.
- For new users, clicking on the “Create Account” button will redirect them to the Sign Up Page.

**2. Sign up Page**

- Sign up.
- If the user inputs “name”, “id”, “password”, “password confirm”, and clicks on the “Sign Up” button, the user is redirected to the Login page.

**3. Tutorial Page**

- A few pages to introduce new users to the app's features.

### Home

<img width="1096" alt="home" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/c8be2493-75a5-4db9-bf49-eb8977c4bf19">

**1. Home/Main Page**

- Manage pineapple avatar, farm view, user information, settings, and editing
- If the user clicks on the edit icon, the user can customize Avatar/Farm on Edit Avatar/Farm Page.
- If the user clicks on the settings icon, the user can view/edit the settings. 
- If the user clicks on the Pineapple image icon, the user is redirected to the Pineapple Diary List Page, and can write a new diary, view the existing diary list, view/edit the selected diary.
- If the user clicks on the “Prediction Model” icon, the user can input necessary data to predict pineapple disease and view prediction results & recommendations.
- If the user clicks on the “Friends” icon, the user can view the friend list, search for new friends and send friend requests, view the friend home page and his/her diaries.
- If the user clicks on the “Notification” icon, the user can view the incoming notifications. 
- If the user clicks on the “User Profile” icon, the user can view/edit personal profile.  

**2. Edit Avatar/Farm Page**

- The user can edit/customize Avatar/Farm information by clicking on the “Edit” icons, respectively. Clicking on the “Edit” icon redirects users to Edit Avatar/Farm Page.

**3. Edit Avatar, Edit Farm Page**
 
- The user can choose from different Avatar/Farm icons, clicking on the “Save” button will reflect the changes.

### Pineapple Diaries

<img width="858" alt="diary" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/7dfd402f-cf7a-4acb-b6fc-e38ccf589c83">

**1. New Diary Page**

- The user can input title, date, category, weather(default value is used in case of no input) data and write a diary below. 
If the user clicks on the “Save” button, the new diary is added to the Pineapple Diary List.

**2. Pineapple Diary List Page**

- The user can view the existing Pineapple Diary List.
- If the user clicks on the + icon, the user is redirected to the New Diary Page, and can write a new diary.
- If the user clicks on one of the diaries in the list, the user is redirected to the Diary Detail page, and can view the clicked diary in detail. 

**3. Diary Detail page**

- The user can view the previously clicked Pineapple Diary, including its title, date, category, weather. 
- Editing the information is enabled, and clicking on the “Save” button will reflect the changes.

### Prediction Model

<img width="1083" alt="prediction model" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/720ed7f8-4964-4d5b-b070-5831b2d6e94d">

**1. Input Page**

- The user can input temperature, humidity, rainfall, soil characteristics, wind, sunlight data to predict pineapple disease.
- If the user clicks on the “Submit” button, the user is redirected to the Output Result Page, and can view prediction results & recommendations.

**2. Output Result Page**

- The user can view brief pineapple disease prediction results & recommendations based on the imputed data from the Input Page.
- If the user clicks on the “More” button, the user can view more detailed information on prediction results & recommendations, respectively.

**3. Prediction Result Details, Recommendation Details Page**

- The user can view detailed information on prediction results & recommendations, respectively.

### Friends

<img width="1066" alt="friend" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/d22f6dfb-f36c-4601-821b-aaf470833ca9">

**1. Friend list Page**

- The user can view the friend list. 
- If the user clicks on one of the friends in the list, the user is redirected to the Friends Home and Diary Page and can view the friend’s pine farm and pine diary.
- If the user clicks on “Add New Friend”, the user is redirected to Add/Search Friend Page and can search/add friends.

**2.  Add/Search Friend Page**

- The user can search with the username, and the relevant user list appears as the search result.
- If the user clicks on one of the add friend icons, that user is added to the Friend list Page. 

**3. Friends Home and Diary Page**

- The user can view the friend’s pine farm and pine diary list.
- If the user clicks on one of the friend’s diary lists, the user is redirected to the Friends Diary Detail Page and can view that diary in detail. 

**4. Friends Diary Detail Page**

- The user can view the previously clicked friend’s Pineapple Diary, including its title, date, category, weather. 

### Other Pages

**Notification Page**

<img width="209" alt="notification" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/87fd0826-0a2a-481b-b4ff-369242d7768f">

- The user can view all the incoming notifications. 

**App Settings Page**

<img width="213" alt="setting" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/12f0bd16-aaf0-40f1-831f-8c8bf5e96bc4">

- The user can view/edit app settings. 

**User Profile Page**

<img width="202" alt="userprofie" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/4491b5c9-b742-48cf-9bfc-9d92507d38c4">

- The user can view User Image, User Name, User ID.
- The user can edit User Image, User Name, User ID by clicking on the “Edit” icon, respectively.

# WireFrame

**Adding it all up**

<img width="468" alt="wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/113978737/3184cdbb-c7c1-4919-803f-d1537bd8152a">


# Testing Plan

## Acceptance Testing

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

## Prediction Model Testing

### Test Environment Setup:
- Isolate the test environment with all necessary libraries for VAR and VARIMA model execution.

### Data Preparation:
- Clean the dataset to handle missing values and outliers.

### Testing Phases:

**Phase 1: Model Validation**
- Implement k-fold cross-validation and record error estimates.

**Phase 2: Accuracy Testing**
- Compare model predictions with actual historical outcomes using SMAPE (Symmetric Mean Absolute Percentage Error) and RMSE (Root Mean Square Error) metrics.

  - **SMAPE** is an accuracy measure based on percentage errors. It is defined as the average of the absolute differences between the predicted and actual values, divided by the average of the actual values, giving a percentage that describes the error size relative to the actual value. This metric is useful for comparative forecasting as it is scale-independent.

  - **RMSE** measures the square root of the average of the squares of the errors. This metric emphasizes larger errors and is useful when large errors are particularly undesirable.

**Phase 3: Performance Testing**
- Analyze time series for stationarity and perform model fitting.
- Conduct residual analysis to ensure residuals resemble white noise.

**Phase 4: Scenario Testing**
- Test models under varied weather scenarios to evaluate forecast reliability.

**Phase 5: Robustness Testing**
- Perform sensitivity analysis to assess model response to input variations.
- Apply stress testing by evaluating model performance with large data volumes.

**Phase 6: Model Comparisons**
- Compare the performance with 5 variables against 6 variables using the predetermined error metrics.


## Unit Testing & Integration Testing

### Framework to be Used:

**Unit Testing:** 

- JUnit for individual unit testing

**Integration Testing:**

- Espresso for UI testing


### Coverage Goals:

- Achieve at least 80% code coverage for unit testing, ensuring main functionalities are thoroughly tested

- Achieve at least 70% code coverage for integration testing, ensuring all components work together effectively

### Strategies:

**Unit Testing:** Done by Pair Programmers

- Test the smallest parts of the application in isolation (e.g., functions, classes)

**Integration Testing:** Done by Project Manager

- Ensure that the different modules/parts of the application work together