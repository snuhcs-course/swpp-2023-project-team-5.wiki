This is a design document for an Android app 'I'm pine thank you'

## Document History

+ Version 1.0 (Latest)

## System Design

## System Architecture
![Service Architecture drawio](https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/63243692/2f1e42c3-a253-4122-b17d-557782230533)


## Class Diagram
<em>TBD</em>


## Data Model
![I'm_pine_thank_you-ER diagram](https://github.com/snuhcs-course/swpp-2023-project-team-5/assets/63243692/5ec59446-ab35-4879-8988-b6d8121071eb)


## Implemantation Detail

+ **App**  
Android app 'I'm pine thank you' is developed with JAVA.

  ---
  Android API Version: 34  
  Java Version : 11  

  --- 

+ **Server**  
The server used Django-Rest-Framework (DRF) to power rest-API server and it is hosted on an AWS EC2 instance, offering scalability and reliability.

+ **Database**  
Data is securely stored in an AWS RDS MySQL database, seamlessly integrated with our server.

+ **Machine Learning Model**  
TBD


## API List

### User Group

| Endpoint           | HTTP Method | Description         | Request Parameters   | Response Status Codes               | Response Body         |
|--------------------|-------------|---------------------|----------------------|-------------------------------------|-----------------------|
| `/api/users`       | GET         | Get a list of users |                      | 200 OK<br>404 Not Found             | List of users         |
| `/api/users/{id}`  | GET         | Get a user by ID    | ID                   | 200 OK<br>404 Not Found             | User object           |
| `/api/users`       | POST        | Create a new user   | User data (JSON)     | 201 Created<br>400 Bad Request      | Created user object   |
| `/api/users`       | PUT         | Update a user       | ID, User data (JSON) | 200 OK<br>404 Not Found             | Updated user object   |
| `/api/users`       | DELETE      | Delete a user       | ID                   | 204 No Content<br>404 Not Found     | N/A                   |


### Plant Group

| Endpoint                            | HTTP Method | Description                     | Request Parameters                              | Response Status Codes              | Response Body             |
|-------------------------------------|-------------|---------------------------------|-------------------------------------------------|------------------------------------|---------------------------|
| `/api/plants/user/{user_id}`        | GET         | Get a list of user's plants     | User ID                                         | 200 OK<br>404 Not Found            | List of plant objects     |
| `/api/plants/{plant_id}`            | GET         | Get a plant by ID               | Plant ID                                        | 200 OK<br>404 Not Found            | Plant object              |
| `/api/plants`                       | POST        | Create a new plant              | User ID (in request body)<br> Plant data (JSON) | 201 Created<br>400 Bad Request     | Created plant object      |
| `/api/plants`                       | PUT         | Update a plant                  | Plant ID<br> Plant data (JSON)                  | 200 OK<br>404 Not Found            | Updated plant object      |
| `/api/plants`                       | DELETE      | Delete a plant                  | Plant ID                                        | 204 No Content<br>404 Not Found    | N/A                       |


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

## Frontend Design

1. Log in Page

- Log in (for the registered user only).
- If the user inputs the valid “id”, “password’ and clicks on “Login” button, the user is redirected to the home page.
- For new users, clicking on the “Create Account” button will redirect them to the Sign Up Page.

2. Sign up Page

- Sign up.
- If the user inputs “name”, “id”, “password”, “password confirm”, and clicks on the “Sign Up” button, the user is redirected to the Login page.

3. Tutorial Page

- A few pages to introduce new users to the app's features.

4. Home/Main Page:

- Manage pineapple avatar, farm view, user information, settings, and editing
- If the user clicks on the edit icon, the user can customize Avatar/Farm on Edit Avatar/Farm Page.
- If the user clicks on the settings icon, the user can view/edit the settings. 
- If the user clicks on the Pineapple image icon, the user is redirected to the Pineapple Diary List Page, and can write a new diary, view the existing diary list, view/edit the selected diary.
- If the user clicks on the “Prediction Model” icon, the user can input necessary data to predict pineapple disease and view prediction results & recommendations.
- If the user clicks on the “Friends” icon, the user can view the friend list, search for new friends and send friend requests, view the friend home page and his/her diaries.
- If the user clicks on the “Notification” icon, the user can view the incoming notifications. 
- If the user clicks on the “User Profile” icon, the user can view/edit personal profile.  

5. Edit Avatar/Farm Page:

- The user can edit/customize Avatar/Farm information by clicking on the “Edit” icons, respectively. Clicking on the “Edit” icon redirects users to Edit Avatar/Farm Page.

6. Edit Avatar, Edit Farm Page:
 
- The user can choose from different Avatar/Farm icons, clicking on the “Save” button will reflect the changes.

7. New Diary Page:

- The user can input title, date, category, weather(default value is used in case of no input) data and write a diary below. 
If the user clicks on the “Save” button, the new diary is added to the Pineapple Diary List.

8. Pineapple Diary List Page:

- The user can view the existing Pineapple Diary List.
- If the user clicks on the + icon, the user is redirected to the New Diary Page, and can write a new diary.
- If the user clicks on one of the diaries in the list, the user is redirected to the Diary Detail page, and can view the clicked diary in detail. 

9. Diary Detail page:

- The user can view the previously clicked Pineapple Diary, including its title, date, category, weather. 
- Editing the information is enabled, and clicking on the “Save” button will reflect the changes.

10. Input Page:

- The user can input temperature, humidity, rainfall, soil characteristics, wind, sunlight data to predict pineapple disease.
- If the user clicks on the “Submit” button, the user is redirected to the Output Result Page, and can view prediction results & recommendations.

11. Output Result Page:

- The user can view brief pineapple disease prediction results & recommendations based on the imputed data from the Input Page.
- If the user clicks on the “More” button, the user can view more detailed information on prediction results & recommendations, respectively.

12. Prediction Result Details, Recommendation Details Page: 

- The user can view detailed information on prediction results & recommendations, respectively.

13. Friend list Page:

- The user can view the friend list. 
- If the user clicks on one of the friends in the list, the user is redirected to the Friends Home and Diary Page and can view the friend’s pine farm and pine diary.
- If the user clicks on “Add New Friend”, the user is redirected to Add/Search Friend Page and can search/add friends.

14.  Add/Search Friend Page

- The user can search with the username, and the relevant user list appears as the search result.
- If the user clicks on one of the add friend icons, that user is added to the Friend list Page. 

15. Friends Home and Diary Page

- The user can view the friend’s pine farm and pine diary list.
- If the user clicks on one of the friend’s diary lists, the user is redirected to the Friends Diary Detail Page and can view that diary in detail. 

16. Friends Diary Detail Page

- The user can view the previously clicked friend’s Pineapple Diary, including its title, date, category, weather. 

17. Notification Page

- The user can view all the incoming notifications. 

18. App Settings Page

- The user can view/edit app settings. 

19. User Profile Page

- The user can view User Image, User Name, User ID.
- The user can edit User Image, User Name, User ID by clicking on the “Edit” icon, respectively.


## Testing Plan
<em>TBD</em>