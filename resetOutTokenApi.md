### Overview

The resetOutTokenApi endpoint is utilized for resetting a user's password using a token. This endpoint is specifically designed for scenarios where users are logged out or do not have an active session. It allows users to update their password by providing a token sent to their email during a password reset [request](https://industrialiot.onrender.com/api/resetpass).

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/resetouttoken`
* **Method:** `PUT`

### Request Parameters
- **Headers:**

    - **Content-Type:** application/json

* **Body Parameters:**

    | Parameter | Type   | Description                          |
    |-----------|--------|--------------------------------------|
    | `token`   | String | 	Token received via email (required) |
    | `new`     | String | 	New password (required)             |

    > Note: Do not forget to do a client side verification for newpass to confirm that user is aware of characters of his password.

### Responses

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
       "Error": "Invalid Token"
    }
    ```

    - **Description:** Indicates an invalid or unrecognized token provided.

  - **Status Code:** 400 Bad Request
    - **Response Body:**

    ```json
    {
       "Error": "Expired token"
    }
    ```

    - **Description:** Indicates that the token has expired.

### Usage

1. **Request Method:** `PUT`
2. **Endpoint URL:** `https://industrialiot.onrender.com/api/resetouttoken`
3. **Header:** 

   ```http
    Content-Type: application/json
    ```

4. **Request Body:**
    ```json
    {
        "token": "<RESET_TOKEN>",
        "new": "<NEW_PASSWORD>"
    }
    ```


### Additional Information

For utilizing the OTP sent for verification purpose in other to complete password reset, [click here](https://github.com/n1lby73/industrial-IOT/wiki/resetOutTokenApi). Please ensure to perform a client-side logout before initiating the GET request in cases where the user is not logged in or does not remember their current password.