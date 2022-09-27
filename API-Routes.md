# Api Routes

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required"
      }
    }
    ```

## Events

### Get all Events of the Current User

Returns all the Events created by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/events/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Events": [
        {
          "id": 1,
          "userId": 1,
          "name": "OktoberFest",
          "description": "Established in 1961. Be in Munich, Germany in your city!",
          "state": "NY",
          "city": "New York",
          "zipcode": 10003,
          "lat": 1234.45,
          "lng": 678.90,
          "date": 9/30/2022,
          "start_time": 06:00pm,
          "end_time": 12:00am
        }
      ]
    }
    ```

### Get all Events

Returns all the events.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/events
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Events": [
        {
          "id": 1,
          "userId": 1,
          "name": "OktoberFest",
          "description": "Established in 1961. Be in Munich, Germany in your city!",
          "state": "NY",
          "city": "New York",
          "zipcode": 10003,
          "lat": 1234.45,
          "lng": 678.90,
          "date": 9/30/2022,
          "start_time": 06:00pm,
          "end_time": 12:00am
        }
      ]
    }
    ```

### Get details of an event by id

Returns the details of an event specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/events/:eventId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
       {
          "id": 1,
          "userId": 1,
          "name": "OktoberFest",
          "description": "Established in 1961. Be in Munich, Germany in your city!",
          "state": "NY",
          "city": "New York",
          "zipcode": 10003,
          "lat": 1234.45,
          "lng": 678.90,
          "date": 9/30/2022,
          "start_time": 06:00pm,
          "end_time": 12:00am
        }
  ```

- Error response: Couldn't find a Event with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Event couldn't be found",
      "statusCode": 404
    }
    ```

### Create an Event

Creates and returns a new event.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/events
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "id": 1,
          "userId": 1,
          "name": "OktoberFest",
          "description": "Established in 1961. Be in Munich, Germany in your city!",
          "state": "NY",
          "city": "New York",
          "zipcode": 10003,
          "lat": 1234.45,
          "lng": 678.90,
          "date": 9/30/2022,
          "start_time": 06:00pm,
          "end_time": 12:00am
        }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "id": 1,
          "userId": 1,
          "name": "OktoberFest",
          "description": "Established in 1961. Be in Munich, Germany in your city!",
          "state": "NY",
          "city": "New York",
          "zipcode": 10003,
          "lat": 1234.45,
          "lng": 678.90,
          "date": 9/30/2022,
          "start_time": 06:00pm,
          "end_time": 12:00am
        }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "state": "State is required",
        "city": "City is required",
        "zipcode": "Zip code is required",
        "start_time": "Start time is required",
        "end_time": "End time is required"
      }
    }
    ```

### Update an event by id

Updates and returns an existing event.

- Require Authentication: true
- Require proper authorization: Event must belong to the current user
- Request

  - Method: PUT
  - URL: /api/event/:eventId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "id": 1,
          "userId": 1,
          "name": "OktoberFest",
          "description": "Established in 1961. Be in Munich, Germany in your city!",
          "state": "NY",
          "city": "New York",
          "zipcode": 10003,
          "date": 9/30/2022,
          "start_time": 06:00pm,
          "end_time": 12:00am
        }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
        {
          "id": 1,
          "userId": 1,
          "name": "OktoberFest",
          "description": "Established in 1961. Be in Munich, Germany in your city!",
          "state": "NY",
          "city": "New York",
          "zipcode": 10003,
          "lat": 1234.45,
          "lng": 678.90,
          "date": 9/30/2022,
          "start_time": 06:00pm,
          "end_time": 12:00am
        }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "state": "State is required",
        "city": "City is required",
        "zipcode": "Zip code is required",
        "start_time": "Start time is required",
        "end_time": "End time is required"
      }
    }
    ```

- Error response: Couldn't find a event with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Event couldn't be found",
      "statusCode": 404
    }
    ```

### Delete an Event by id

Deletes an existing event.

- Require Authentication: true
- Require proper authorization: Event must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/events/:eventId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Event with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Event couldn't be found",
      "statusCode": 404
    }
    ```

## REVIEWS

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/reviews/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "eventId": 1,
          "review": "This was an awesome spot!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "Event": {
            "id": 1,
            "ownerId": 1,
            "address": "123 Disney Lane",
            "city": "San Francisco",
            "state": "California",
            "country": "United States of America",
            "lat": 37.7645358,
            "lng": -122.4730327,
            "name": "App Academy",
            "price": 123
          }
        }
      ]
    }
    ```

### Get all Reviews by an event's id

Returns all the reviews that belong to an event specified by id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/event/:eventId/reviews
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "eventId": 1,
          "review": "This was an awesome spot!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          }
        }
      ]
    }
    ```

- Error response: Couldn't find an event with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Spot couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Review for an event based on the event's id

Create and return a new review for an event specified by id.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/event/:eventId/reviews
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "This was an awesome event!",
      "stars": 5
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "eventId": 1,
      "review": "This was an awesome event!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5"
      }
    }
    ```

- Error response: Couldn't find an event with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Event couldn't be found",
      "statusCode": 404
    }
    ```

- Error response: Review from the current user already exists for the Event

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already has a review for this event",
      "statusCode": 403
    }
    ```

### Edit a Review

Update and return an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request

  - Method: PUT
  - URL: /api/reviews/:reviewId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "This was an awesome event!",
      "stars": 5
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "eventId": 1,
      "review": "This was an awesome event!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5"
      }
    }
    ```

- Error response: Couldn't find a Review with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Review

Delete an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/reviews/:reviewId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Review with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```
