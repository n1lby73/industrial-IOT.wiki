The purpose of this endpoint is to enable users to access the platform and assert full control over the state of the three-phase electric motor connected to the ESP32 microcontroller through a secure login portal.

# Usage

to make a request to the login route:

* **Request method ==>** `post`
* **Data ==>** `{"email": "usersEmail@email.com", "password": "users Password"}`
* **Endpoint ==>** `https://industrialiot.onrender.com/api/loginapi`

# Example

**HTML Block:**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login Page</title>
    <script src="yourJsFile.js"></script>
</head>
<body>

<h1>Login</h1>

<form name="loginForm" onsubmit="return submitForm()">
    <label for="email">Email:</label>
    <input type="email" name="email" required><br>

    <label for="password">Password:</label>
    <input type="password" name="password" required><br>

    <button type="submit">Login</button>
</form>

</body>
</html>
```

**JS Block:**

```
function submitForm() {
    const email = document.forms["loginForm"]["email"].value;
    const password = document.forms["loginForm"]["password"].value;

    const formData = {
        email: email,
        password: password
    };

    fetch('https://industrialiot.onrender.com/api/loginapi', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(formData)
    })
    .then()
    .then()
    .catch();

    return false;
}
```

# Output

on making this request, you'll be presented with two token:

* Access token
* Refresh token

## sample
```
{
    "msg": "login successful",
    "token": {
        "access_token": " access token value",
        "refresh_token": "refresh token value"
    }
}
```
Please be aware that to access all other routes, you must use a specific token. It's imperative that you store your refresh token securely and use it to generate a new access token before it expires due to security reasons. Failure to do so will result in an interrupted user experience that nobody wants.

You should store the refresh token in local storage or any other storage method that suits your preference to easily retrieve it when the access token is expired. If the access token has timed out, you will receive the following message: 

```
{
    "message": "expired token"
}
```

_same message would be received if the refresh token is expired_

Instead of forcing the user to re-authorize, use the stored refresh token to generate a new [access token](https://github.com/n1lby73/industrial-IOT/wiki/refreshApi).

User data embedded in the token includes:

* email
* username
* role
* verified

Role and verified indicating the user role (for usage access) and if the user has verified his or her email 