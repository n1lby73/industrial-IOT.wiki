The purpose of this endpoint is to allow api consumers be able to retrieve a new access token


# Usage

To make a request to the register route:

* **Request method ==>** `GET`

* **Endpoint ==>** `https://industrialiot.onrender.com/api/refreshjwt`

### Prerequisite

The token needed to access this endpoint is that which was presented to you during the [login](https://github.com/n1lby73/industrial-IOT/wiki/loginApi) process 

# Example

### HTML Block:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Refresh JWT Example</title>
</head>
<body>

    <button id="refreshTokenBtn">Refresh Token</button>

    <script src="refreshToken.js"></script>
</body>
</html>
```

### Js Block:

```
document.addEventListener('DOMContentLoaded', function () {
    // Attach an event listener to the button
    var refreshTokenBtn = document.getElementById('refreshTokenBtn');
    refreshTokenBtn.addEventListener('click', refreshAccessToken);
});

function refreshAccessToken() {

    // Replace 'your_access_token_here' with the actual access token obtained during the login process
    var refreshToken = localStorage.getItem('refresh_token');

    // Replace 'https://api.example.com/data' with your API endpoint
    var apiEndpoint = 'https://industrialiot.onrender.com/api/refreshjwt';

    // Make the request with the access token in the Authorization header
    fetch(apiEndpoint, {
        method: 'GET',
        headers: {
            'Authorization': 'Bearer ' + refreshToken,
        }
    })
    .then()
    .then()
    .catch();
}
```
# Output
```
{
    "access_token": "token"

}
```