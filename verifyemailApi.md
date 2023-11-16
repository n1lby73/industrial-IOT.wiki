### Overview

The Email Verification API allows users to verify their email addresses using a one-time password (OTP) generated and sent to their registered email. Upon successful verification, the user's email will be marked as verified.

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/verifyemail`
* **Method:**`PUT`


### Authentication

- This endpoint requires a valid JSON Web Token (JWT) obtained by [logging](https://github.com/n1lby73/industrial-IOT/wiki/loginApi) in to the system.

### Request Parameters


- **Headers:**
    - **Content-Type:** application/json

| Parameter | Type   | Description                                    |
|-----------|--------|------------------------------------------------|
| `otp`     | String | The one-time password received via email.       |

### Responses

- **Success Response:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
        "Success": "Email verified successfully"
    }
    ```
- **Error Responses:**
  - **Status Code:** 401 Unauthorized
    - **Response Body:**
      ```json
      {
          "error": "Token has expired. Please re-authenticate."
      }
      ```
    - **Reason:** The authentication token has expired.
  - **Status Code:** 500 Internal Server Error
    - **Response Body:**
      ```json
      {
          "Error": "verification unsuccessful",
          "Details": "Details about the encountered error"
      }
      ```
    - **Reason:** Failed to complete the email verification process due to an internal server error.

### Usage

1. **Request Method:** `PUT`
2. **Endpoint URL:** `https://industrialiot.onrender.com/api/verifyemail`
3. **Header:** Include the JWT obtained during login in the Authorization header.
    ```
    Authorization: Bearer <JWT>
    Content-Type: application/json
    ```
4. **Request Body:** JSON object containing the OTP received via email.
    ```json
    {
        "otp": "Your_One_Time_Password"
    }
    ```

### Response (Success)
* **Status:** 200 OK
* **Response Body:**
    ```json
    {
        "Success": "Email verified successfully"
    }
    ```

### Response (Error)
* **Status:** 401 Unauthorized
* **Response Body:**
    ```json
    {
        "error": "Token has expired. Please re-authenticate."
    }
    ```