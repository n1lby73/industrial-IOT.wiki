### Overview

The Synchronize Hardware Changes API endpoint serves as a communication link for the microcontroller. Utilizing the PUT method, this endpoint facilitates the microcontroller's ability to update and emit the current state when a push button is pressed to modify the state locally, reflecting physical changes visible on the microcontroller. It expects two essential parameters in the request body - status and pin. This API synchronizes changes within the hardware, allowing the microcontroller to update its internal state and emit the updated status via SocketIO to reflect changes on the web interface.

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/synchardchanges`
* **Method:**`PUT`

### Request Parameters
- **Headers:**

    - **Content-Type:** application/json

* **Body Parameters:**

| Parameter | Type   | Description            |
|-----------|--------|------------------------|
| status    | String | New state (required)   |
| pin       | String | Hardware pin (required)|

### Responses

- **Success Response:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
        "success": "<NEW_STATE>"
    }
    ```
    - **Description:** Indicates successful synchronization of the hardware state with the provided status.

### Usage

1. **Request Method:** `PUT`
2. **Endpoint URL:** `https://industrialiot.onrender.com/api/synchardchanges`
3. **Header:** 

   ```http
    Content-Type: application/json
    ```
4. **Request Body:**
    ```json
    {
        "status": "<NEW_STATE>",
        "pin": "<HARDWARE_PIN>"
    }
    ```
    > Note: The `status` field in the request body should only contain either `0` or `1` to represent the new state.

### Additional Information

For details on consumed pins and functions, [check here]().