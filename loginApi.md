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

    fetch('https://industrialiot.onrender.com/api/loginapi
***
', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(formData)
    })
    .then(response => response.json())
    .then(data => handleApiResponse(data))
    .catch(error => handleApiError(error));

    return false;
}
```