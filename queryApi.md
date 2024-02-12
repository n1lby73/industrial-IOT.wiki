### Overview

<!-- The Query API enables microcontroller integration, allowing retrieval of switch states based on specified PINs from the database. -->
The Query API is exclusively designed for microcontroller integration, facilitating the retrieval of switch states based on specified PINs from the database.

### Endpoint URL

* **URL:** `https://industrialiot.onrender.com/api/query`
* **Method:**`POST`

### Request Parameters
- **Headers:**

    - **Content-Type:** `application/json`

* **Body Parameters:**

| Parameter | Type   | Description                                    |
|-----------|--------|------------------------------------------------|
| `pin`     | String | 	PIN for switch querying (required)       |

### Responses

- **Success Response:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
      "success": "<STATE>",
    }
    ```
    - **Description:** Returns the state of the device specified by the provided pin either `0` indicating OFF or `1` indicating ON.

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

For details on consumed pins and functions, [check here](https://github.com/n1lby73/industrial-IOT/wiki/micro-controller#gpio-definition).