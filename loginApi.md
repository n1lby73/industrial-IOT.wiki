This endpoint as named is used to create a login portal for every user to login to in order to access the platform and manipulate the state of the three phase electric motor connected to the esp32 micro-controller

# Usage

to make a request to the login route:

* **Request method:** `post`
* **Data:** `{"email": "usersEmail@email.com", "password": "users Password"}`
* **Endpoint** `https://industrialiot.onrender.com/api/loginapi`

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

This token can only be used to access all other route and due to security reasons has a very very small lifespan, now in other to not give user a bad experience, you'll have to store your refresh token securely and use them in generating a new access token till the lifespan of the refresh token is due
* _check out how to generate new access token [here]()_