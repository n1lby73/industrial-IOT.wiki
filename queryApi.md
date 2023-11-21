### Overview

The Query API endpoint retrieves the state of the device connected to the specified pin via the micro-controller.

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/query`
* **Method:**`POST`

### Request Parameters
- **Headers:**

    - **Content-Type:** `application/json`

* **Body Parameters:**

| Parameter | Type   | Description                                    |
|-----------|--------|------------------------------------------------|
| `pin`     | String | Device pin (required)       |

### Responses

- **Success Response:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
        "motor state": "<DEVICE_STATE>",
    }
    ```
    - **Description:** Returns the state of the device specified by the provided pin.

- **Error Responses:**
  - **Status Code:** 404 NOT FOUND
    - **Response Body:**
      ```json
      {
          "state": "<DEVICE_STATE>"
      }
      ```
    - **Description:** Indicates incorrect credentials provided.

  - **Status Code:** 500 Internal Server Error
    - **Response Body:**
      ```json
      {
          "Error": "Could not login",
          "Details": "<ERROR_DETAILS>"
      }
      ```
    - **Description:**  Indicates a server error during login.

### Usage

1. **Request Method:** `POST`
2. **Endpoint URL:** `https://industrialiot.onrender.com/api/verifyemail`
3. **Header:** `Content-Type: application/json`
4. **Request Body:** Users login credentials.
    ```
    {
        "email": "user@example.com",
        "password": "user_password"
    }
    ```

