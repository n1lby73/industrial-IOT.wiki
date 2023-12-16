### Overview

The Email Verification API allows users to verify their email addresses using a one-time password (OTP) generated and sent to their registered email. Upon successful verification, the user's email will be marked as verified.

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/verifyemail`
* **Method:**

    1. `POST ==> For completing email verification`

    2. `PUT ==> For changing email where otp is sent to - for cases of typo during registration`

    3. `GET ==> Requesting new OTP - cases of expired OTP`

### Request Parameters
- **Headers:**

  - **Content-Type:** application/json

* **Body Parameters:**

    * **For `POST` method:**

        | Parameter | Type   | Description                                            |
        |-----------|--------|--------------------------------------------------------|
        | `otp`     | String | 	The one-time password received via email (required).  |
        | `email`   | String | 	User's email where otp was sent (required)            |

    * **For `PUT` method:**

        | Parameter    | Type   | Description                      |
        |--------------|--------|----------------------------------|
        | `email`      | String | 	User's initial email address used in the registering phase (required) |
        | `newEmail`   | String |   New email to send OTP code (required) |

    * **For `GET` method:**

        | Parameter | Type   | Description                      |
        |-----------|--------|----------------------------------|
        | `email`   | String | 	User's email address (required) |

### Responses

* **For `POST` method:**

    - **Success Response:**
      - **Status Code:** 200 OK
      - **Response Body:**

      ```json
      {
        "Success": "Email verified successfully"
      }
      ```

    - **Error Responses:**

    - **Status Code:** 409 Conflict
      - **Response Body:**

        ```json
        {
          "Msg":"email verification already completed"
        }
        ```

      - **Reason:** The email sent to verify has already been verified

    - **Status Code:** 400 Bad Request
      - **Response Body:**

        ```json
        {
          "Error": "Invalid otp entered"
        }
        ```
      - **Reason:** User input a wrong OTP that was not stored in the database

    - **Status Code:** 400 Bad Request
      - **Response Body:**

        ```json
        {
          "error": "Expired otp, request for a new one"
        }
        ```
      - **Reason:** OTP timeout has elapsed

    - **Status Code:** 500 Internal Server Error
      - **Response Body:**

        ```json
        {
          "Error": "Failed to update db", 
          "Details": <error details>
        }
        ```
      - **Reason:** Indicates an error to populate database with new data within the server

    - **Status Code:** 500 Internal Server Error
      - **Response Body:**

        ```json
        {
          "Error": "verification unsuccessfull",
          "Details": <error details>
        }
        ```
      - **Reason:** Indicates an error to complete email verification 

* **For `PUT` method:**

    - **Success Response:**
      - **Status Code:** 200 OK
      - **Response Body:**
        ```json
        {
            "Msg": "Password updated successfully"
        }
        ```
        - **Description:** Indicates a successful password update.

    - **Error Responses:**
      - **Status Code:** 400 Bad Request
        - **Response Body:**
          ```json
          {
              "Error": "Incorrect old password, logout to reset password or try again"
          }
          ```
        - **Description:** Indicates an incorrect current password provided.

      - **Status Code:** 401 Unauthorized
        - **Response Body:**
          ```json
          {
               "Error": "User not logged in or invalid JWT token"
          }
          ```
        - **Description:** Indicates the user is not logged in or has an invalid JWT token.updated.

      - **Status Code:** 500 Internal Server Error
        - **Response Body:**
          ```json
          {
               "Error": "Failed to update password",
               "Details": "<Error Details>"
          }
          ```
        - **Description:** Indicates a failure to update the password due to an internal server error.

* **For `GET` method:**

    - **Success Response:**
      - **Status Code:** 200 OK
      - **Response Body:**
        ```json
        {
            "Msg": "Token sent to email"
        }
        ```
        - **Description:** Indicates  successful token generation and email sent for OTP verification.

    - **Error Responses:**
      - **Status Code:** 400 Bad Request
        - **Response Body:**
          ```json
          {
              "Error": "Incorrect email or email not registered"
          }
          ```
        - **Description:** Indicates an incorrect email provided or the email not being registered..

      - **Status Code:** 500 Internal Server Error
        - **Response Body:**
          ```json
          {
               "Error": "Failed to send OTP email",
               "Details": "<Error Details>"
          }
          ```
        - **Description:** Indicates a failure to send the OTP email due to an internal server error.

### Usage

* **For `PUT` method:**

    1. **Request Method:** `PUT`
    2. **Endpoint URL:** `https://industrialiot.onrender.com/api/resetpass`
    3. **Header:** 

       ```http
        Authorization: Bearer <JWT>
        Content-Type: application/json
        ```

    4. **Request Body:**
        ```json
        {
            "oldpass": "<CURRENT_PASSWORD>",
            "newpass": "<NEW_PASSWORD>"
        }
        ```
        > Note: Replace `<CURRENT_PASSWORD>` with the user's current password and `<NEW_PASSWORD>` with the desired new password.

* **For `GET` method:**

    1. **Request Method:** `GET`
    2. **Endpoint URL:** `https://industrialiot.onrender.com/api/resetpass`
    3. **Header:** 

       ```http
        Content-Type: application/json
        ```

    4. **Request Body:**
        ```json
        {
            "email": "<USER_EMAIL>"
        }
        ```

### Additional Information

For utilizing the OTP sent for verification purpose in other to complete password reset, [click here](https://github.com/n1lby73/industrial-IOT/wiki/resetOutTokenApi). For more details on this, check [here](https://github.com/n1lby73/industrial-IOT/wiki/Before-request-endpoint#verify-user-login)

> Please ensure to perform a client-side logout before initiating the GET request in cases where the user is not logged in or does not remember their current password.

### Authentication

- This endpoint requires a valid JSON Web Token (JWT) obtained by [logging](https://github.com/n1lby73/industrial-IOT/wiki/loginApi) in to the system.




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