<!--The purpose of this endpoint is to allow users to sign up through the platform and depending on the users permission see things they'll be assigned to 


# Usage

To make a request to the register route:

* **Request method ==>** `POST`

* **Data ==>** `{
                     "email": "usersEmail@email.com", "username": "users username", "password": "usersPassword"
}`

* **Endpoint ==>** `https://industrialiot.onrender.com/api/register`

# Example

### HTML Block:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registration Page</title>
</head>
<body>

<h1>Register</h1>

<form id="registerForm" onsubmit="registerUser(event)">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username" required><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required><br>

    <label for="password">Password:</label>
    <input type="password" id="password" name="password" required><br>

    <label for="confirmPassword">Confirm Password:</label>
    <input type="password" id="confirmPassword" name="confirmPassword" required><br>

    <button type="submit">Register</button>
</form>

<script src="register.js"></script>
</body>
</html>


```
**_Note: for the register route, it is required of the frontend dev to validate that user is inputing the right password by using the password and confirm password method_**

### JS Block:

```
function registerUser(event) {
    event.preventDefault();

    // Get values from the form
    const username = document.getElementById("username").value;
    const email = document.getElementById("email").value;
    const password = document.getElementById("password").value;
    const confirmPassword = document.getElementById("confirmPassword").value;

    // Check if passwords match
    if (password !== confirmPassword) {
        alert('Passwords do not match. Please confirm your password.');
        return;
    }

    // Create an object with the registration data
    const registrationData = {
        username: username,
        email: email,
        password: password
    };

    // Make an HTTP POST request to the registration API endpoint
    fetch('https://industrialiot.onrender.com/api/register', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(registrationData)
    })
    .then(response => response.json())
    .then(data => handleRegistrationResponse(data))
    .catch(error => console.error('Error:', error));
}

function handleRegistrationResponse(data) {
    // Handle the API response, e.g., display a message or redirect
    if (data.success) {
        alert('Registration successful!');
        // You can redirect the user to another page if needed
        // window.location.href = 'success-page.html';
    } else {
        alert('Registration failed: ' + data.error);
    }
}

```

# Output

on success:

```
{
    "Sucess": "new user created and otp sent to mail"
}
```
on error:

```
{
    "Error": "Failed to create user", "Details": str(e)
}
```
**_note: str(e) is a palce holder for other error info the endpoint would return, so never expect str(e) as a result_**

how to utilize the [otp sent](https://github.com/n1lby73/industrial-IOT/wiki/verifyemailApi) or generate a [new otp](https://github.com/n1lby73/industrial-IOT/wiki/genOtpApi) in cases of expired token -->

### Overview

The Registration API endpoint enables user registration by accepting their email, username, and password. Upon successful registration, an email containing a one-time password (OTP) for verification is sent to the provided email address.

### Endpoint URL
* **URL:** `https://industrialiot.onrender.com/api/register`
* **Method:** `POST`

### Request Parameters

- **Headers:**
    - **Content-Type:** application/json

| Parameter | Type   | Description                                    |
|-----------|--------|------------------------------------------------|
| `email`     | String | User's email (required).       |
| `username`  | String | 	User's desired username (required).      |
| `password`  | String | 	User's password (required).      |

>**_Note: for the register route, it is required of the frontend dev to validate that user is inputing the right password by using the password and confirm password method_**

### Responses

- **Success Response:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
        "Success": "new user created and otp sent to mail"
        "email": "<users registered email>"
    }
    ```
    - **Description:** Indicates successful user registration and OTP sent to the provided email.

- **Error Responses:**
  - **Status Code:** 400 Bad Request
    - **Response Body:**
      ```json
      {
          "Error": "Username is already taken"
      }
      ```
    - **Description:** Indicates that the provided username already exists.

  - **Status Code:** 400 Bad Request
    - **Response Body:**
      ```json
      {
          "Error": "Email already exists"
      }
      ```
    - **Description:** Indicates that the provided email is already registered.

  - **Status Code:** 400 Bad Request
    - **Response Body:**
      ```json
      {
          "Error": "Invalid email format"
      }
      ```
    - **Description:** Indicates that the provided email is not in a correct format.

  - **Status Code:** 500 Internal Server Error
    - **Response Body:**
      ```json
      {
          "Error": "Failed to create user",
          "Details": "<ERROR_DETAILS>"
      }
      ```
    - **Description:**  Indicates a server error occurred during user creation.
    

### Usage

1. **Request Method:** `POST`
2. **Endpoint URL:** `https://industrialiot.onrender.com/api/register`
3. **Header:** `Content-Type: application/json`
4. **Request Body:** Users data.

    ```json
    {
        "email": "user@example.com",
        "username": "user123",
        "password": "user_password"
    }
    ```

### Functionality Details

The registerApi endpoint facilitates user registration with email and username uniqueness constraints. It triggers an email containing an OTP for [verification](https://github.com/n1lby73/industrial-IOT/wiki/verifyemailApi) upon successful user creation.