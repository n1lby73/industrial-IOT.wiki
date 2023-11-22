### Overview

The Update Pin State API endpoint enables authorized users to modify the state of a microcontroller pin. This endpoint requires authentication through a JSON Web Token (JWT) and allows for updating the state of a specified pin. It is designed for both direct state alteration and enabling buttons on a webpage to modify the state displayed on the user interface dynamically.

The API facilitates direct modification of pin states by providing the necessary pin number or name along with the desired state (0 or 1). Moreover, it can be integrated into webpage functionalities, empowering buttons to interact with the server, resulting in real-time updates of the displayed pin state.

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/updatepin`
* **Method:**`PUT`

### Request Parameters
- **Headers:**

    - **Authorization:** Bearer <JWT>
    - **Content-Type:** application/json

* **Body Parameters:**

| Parameter | Type   | Description                                    |
|-----------|--------|------------------------------------------------|
| `pin`     | String | 	PIN for switch querying (required)       |
| `state`   | String | 	New state value (0 or 1) (required)       |

### Responses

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

* For details on consumed pins and functions, [check here]().
* For more error message and causes, [check here](https://github.com/n1lby73/industrial-IOT/wiki/Before-request-endpoint#verify-email-request).