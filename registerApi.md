The purpose of this endpoint is to allow users to sign up through the platform and depending on the users permission see things they'll be assigned to 


# Usage

to make a request to the register route:

* **Request method ==>** `post`

* **Data ==>** `{"email": "usersEmail@email.com", "username": "users username", "password": "users Password"}`

* **Endpoint ==>** `https://industrialiot.onrender.com/api/register`

# Example

**HTML Block:**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registration Page</title>
</head>
<body>

<h1>Register</h1>

<form id="registerForm" onsubmit="registerUser(event)">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username" required><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required><br>

    <label for="password">Password:</label>
    <input type="password" id="password" name="password" required><br>

    <label for="confirmPassword">Confirm Password:</label>
    <input type="password" id="confirmPassword" name="confirmPassword" required><br>

    <button type="submit">Register</button>
</form>

<script src="register.js"></script>
</body>
</html>


```
**_Note: for the register route, it is required of the frontend dev to validate that user is inputing the right password by using the password and confirm password method_**

**JS Block:**

```
function registerUser(event) {
    event.preventDefault();

    // Get values from the form
    const username = document.getElementById("username").value;
    const email = document.getElementById("email").value;
    const password = document.getElementById("password").value;
    const confirmPassword = document.getElementById("confirmPassword").value;

    // Check if passwords match
    if (password !== confirmPassword) {
        alert('Passwords do not match. Please confirm your password.');
        return;
    }

    // Create an object with the registration data
    const registrationData = {
        username: username,
        email: email,
        password: password
    };

    // Make an HTTP POST request to the registration API endpoint
    fetch('https://industrialiot.onrender.com/api/register', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(registrationData)
    })
    .then(response => response.json())
    .then(data => handleRegistrationResponse(data))
    .catch(error => console.error('Error:', error));
}

function handleRegistrationResponse(data) {
    // Handle the API response, e.g., display a message or redirect
    if (data.success) {
        alert('Registration successful!');
        // You can redirect the user to another page if needed
        // window.location.href = 'success-page.html';
    } else {
        alert('Registration failed: ' + data.error);
    }
}

```

# Output

on making this request, you'll be presented with two token:

* Access token
* Refresh token

# Access Token

To access all other routes, you must use a specific token. However, due to security reasons, this token has an extremely short lifespan. It is, therefore, imperative that you securely store your refresh token and use it to generate a new access token before the refresh token expires. Failure to do so will result in an interrupted experience for the user.

* _check out how to generate new access token [here]()_