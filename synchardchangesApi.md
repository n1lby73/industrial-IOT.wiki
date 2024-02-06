### Overview

<!-- The Synchronize Hardware Changes API endpoint serves as a communication link for the microcontroller. Utilizing the PUT method, this endpoint facilitates the microcontroller's ability to update and emit the current state when a push button is pressed to modify the state locally, reflecting physical changes visible on the microcontroller. It expects two essential parameters in the request body - status and pin. This API synchronizes changes within the hardware, allowing the microcontroller to update its internal state and emit the updated status via SocketIO to reflect changes on the web interface. -->

<!-- The Synchronize Hardware Changes API endpoint exclusively caters to microcontroller operations, serving as a communication bridge to facilitate seamless hardware state synchronization. Primarily designed for microcontroller use, this API allows the microcontroller to update its internal state and emit the current status via SocketIO. This synchronization occurs in response to a push button triggering physical changes, enabling the microcontroller to reflect these modifications locally.

Utilizing the PUT method, the API expects two crucial parameters in the request body: status and pin. The status parameter represents the new state, while the pin parameter signifies the hardware pin undergoing synchronization. The API ensures the accurate reflection of changes on the web interface through the emitted SocketIO message. -->

The Synchronize Hardware Changes API exclusively manages microcontroller operations, enabling swift hardware state synchronization. Tailored for microcontroller use, it empowers instant status updates via SocketIO. Triggered by physical changes from a push button, this synchronization promptly reflects alterations within the microcontroller's system.

Utilizing the PUT method, it requires two key parameters: status for the new state and pin for hardware pin synchronization. Ensuring accurate web interface updates, it efficiently communicates changes via emitted SocketIO messages.

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/synchardchanges`
* **Method:**`PUT`

### Request Parameters
- **Headers:**

    - **Content-Type:** `application/json`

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

### Real-time Updates
When the pin state is successfully updated through a physical push button connected to the microcontroller, the server emits a socket message to connected clients with the following information:

  - **Socket Message:** localUpdate
  - **Payload:**

    ```json
    {
      "update": "<STATUS>"
    }
    ```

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

For details on consumed pins and functions, [check here](https://github.com/n1lby73/industrial-IOT/wiki/micro-controller).