<!--The purpose of this endpoint is to allow api consumers be able to retrieve a new access token


# Usage

To make a request to the refresh route:

* **Request method ==>** `GET`

* **Endpoint ==>** `https://industrialiot.onrender.com/api/refreshjwt`

### Prerequisite

The token needed to access this endpoint is that which was presented to you during the [login](https://github.com/n1lby73/industrial-IOT/wiki/loginApi) process 

# Example

### HTML Block:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Refresh JWT Example</title>
</head>
<body>

    <button id="refreshTokenBtn">Refresh Token</button>

    <script src="refreshToken.js"></script>
</body>
</html>
```

### Js Block:

```
document.addEventListener('DOMContentLoaded', function () {
    // Attach an event listener to the button
    var refreshTokenBtn = document.getElementById('refreshTokenBtn');
    refreshTokenBtn.addEventListener('click', refreshAccessToken);
});

function refreshAccessToken() {

    // Replace 'your_access_token_here' with the actual access token obtained during the login process
    var refreshToken = localStorage.getItem('refresh_token');

    // Replace 'https://api.example.com/data' with your API endpoint
    var apiEndpoint = 'https://industrialiot.onrender.com/api/refreshjwt';

    // Make the request with the access token in the Authorization header
    fetch(apiEndpoint, {
        method: 'GET',
        headers: {
            'Authorization': 'Bearer ' + refreshToken,
        }
    })
    .then()
    .then()
    .catch();
}
```
# Output
```
{
    "access_token": "token"

}
```-->

### Overview
The Refresh Token API endpoint allows users to refresh their access token by providing a valid refresh token. This action generates a new access token, granting continued access to protected resources.

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/refresh`
* **Method:**`POST`

### Authentication

This endpoint requires a valid refresh token with appropriate JWT configurations.

### Request Parameters
- **Headers:**

    - **Authorization:** `Bearer <REFRESH_TOKEN>`

* **Body Parameters:** None

### Responses

- **Success Response:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
        "access_token": "<NEW_ACCESS_TOKEN>"
    }
    ```
    - Description: Successful token refresh response containing a new access token.


- **Error Responses:**

  - **Status Code:** 401 Unauthorized
    - **Response Body:**
      ```json
      {
          "error": "Missing Authorization Header"
      }
      ```
    - **Description:** Indicates the absence of the Authorization header.

  - **Status Code:** 401 Unauthorized
    - **Response Body:**
      ```json
      {
          "message": "invalid token",
          "error": "<ERROR_DETAILS>"
      }
      ```
    - **Description:** Indicates an invalid refresh token.

### Usage

1. **Request Method:** `POST`
2. **Endpoint URL:** `https://industrialiot.onrender.com/api/refreshjwt`
3. **Header:**  Include the Authorization header with the refresh token in the format: 
   `Bearer <REFRESH_TOKEN>`