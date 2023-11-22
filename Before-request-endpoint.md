### Overview

The application includes before request functions to verify email status and user login state before accessing specific routes. These functions ensure that users have completed email verification and are using the correct HTTP methods based on their login status for particular endpoints.

The request functions are:

* **verifyEmailRequest()**
* **verifyUserLogin()**

### Verify Email Request:
- ### Overview

    The `verifyEmailRequest` function ensures that users accessing specific routes have completed email verification.

- ### Conditions

    * The function runs before requests to routes in verifyEmailRoute.
    * It checks if the user's email has been verified.
    * If email verification is incomplete, an error response is returned.