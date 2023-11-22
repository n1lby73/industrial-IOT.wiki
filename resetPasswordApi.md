### Overview

The Reset Password API offers two distinct methods to facilitate password resets: `GET` and `PUT`. The choice of method depends on the user's authentication status and the need for resetting the password.

When a user is logged in or presents a valid JWT token and intends to change their password, the API expects a PUT request. This method requires the user to input their current password along with the new password.

For scenarios where the user is not logged in or does not recall their current password, it's recommended to perform a client-side logout before initiating a GET request. This method expects the user's email, triggering the sending of an OTP (One-Time Password) to the user's email address. Verification of this OTP enables the user to set a [new password]().


### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/updatepin`
* **Method:**

    1. `PUT`
    2. `GET`

### Request Parameters
- **Headers:**

    - **Authorization:** Bearer <JWT> (for `PUT` method)
    - **Content-Type:** application/json

* **Body Parameters:**

    * **For `PUT` method:**

        | Parameter | Type   | Description                          |
        |-----------|--------|--------------------------------------|
        | `oldpass` | String | 	User's current password (required)  |
        | `newpass` | String | 	User's new password (required)      |

        > Note: Do not forget to do a client side verification for newpass to confirm that user is aware of characters of his password.
    * **For `GET` method:**

        | Parameter | Type   | Description                      |
        |-----------|--------|---------------------------- -----|
        | `email`   | String | 	User's email address (required) |

### Responses

* **For `PUT` method:**

- **Success Response:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
        "Message": "pin updated successfully"
    }
    ```
    - **Description:** Indicates that the pin state was updated successfully.

- **Error Responses:**
  - **Status Code:** 400 Bad Request
    - **Response Body:**
      ```json
      {
          "error": "invalid pin name or number"
      }
      ```
    - **Description:** Indicates an invalid or unrecognized pin number or name provided.

  - **Status Code:** 503 Service Unavailable
    - **Response Body:**
      ```json
      {
          "Alert": "ESP is offline, can't update"
      }
      ```
    - **Description:** Indicates that the ESP is offline, and the pin state cannot be updated.

### Usage

1. **Request Method:** `PUT`
2. **Endpoint URL:** `https://industrialiot.onrender.com/api/updatepin`
3. **Header:** 

   ```json
    Authorization: Bearer <JWT>
    Content-Type: application/json
    ```
4. **Request Body:**
    ```json
    {
        "pin": "<PIN_NUMBER>",
        "state": "<DESIRED_STATE}>"
    }
    ```
    > Note: The `state` field in the request body should only contain either `0` or `1` to represent the desired state.

### Additional Information

For details on consumed pins and functions, [check here]().