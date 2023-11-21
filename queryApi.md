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
          "error": "invalid pin"
      }
      ```
    - **Description:** Indicates that the device specified by the pin was not found.

### Usage

1. **Request Method:** `POST`
2. **Endpoint URL:** `https://industrialiot.onrender.com/api/query`
3. **Header:** `Content-Type: application/json`
4. **Request Body:**
    ```json
    {
        "pin": "<device pin>"
    }
    ```

### Additional Information

For details on consumed pins, functions, and names, [check here]().