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


## Testing Plan