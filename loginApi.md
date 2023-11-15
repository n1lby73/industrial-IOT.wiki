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

# Access Token

To access all other routes, you must use a specific token. However, due to security reasons, this token has an extremely short lifespan. It is, therefore, imperative that you securely store your refresh token and use it to generate a new access token before the refresh token expires. Failure to do so will result in an interrupted experience for the user.

* _check out how to generate new access token [here](https://github.com/n1lby73/industrial-IOT/wiki/registerApi)_

# Refresh Token

The refresh token should be stored in localstorage or any other possible storage methods suiting the developers taste in other to easily access it when the Access token is expired. once the access token is timedout, you'll be greeted with:

```
{
    "message": "expired token"
}
````

so instead of forcing the user for re-authorization, use the stored refresh token to generate a new [access token](https://github.com/n1lby73/industrial-IOT/wiki/registerApi)