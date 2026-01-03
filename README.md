<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Login with Facebook</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Facebook SDK -->
  <script async defer crossorigin="anonymous"
    src="https://connect.facebook.net/en_US/sdk.js">
  </script>

  <style>
    body{
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #f2f2f2;
    }
    .box{
      background: #fff;
      padding: 30px;
      border-radius: 8px;
      text-align: center;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    button{
      background: #1877f2;
      color: #fff;
      border: none;
      padding: 12px 20px;
      font-size: 16px;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover{
      opacity: 0.9;
    }
  </style>
</head>
<body>

<div class="box">
  <h2>Login with Facebook</h2>
  <button onclick="facebookLogin()">Login</button>
  <p id="status"></p>
</div>

<script>
  window.fbAsyncInit = function() {
    FB.init({
      appId      : 'YOUR_FACEBOOK_APP_ID', // 👈 replace
      cookie     : true,
      xfbml      : true,
      version    : 'v19.0'
    });

    FB.getLoginStatus(function(response) {
      statusChangeCallback(response);
    });
  };

  function statusChangeCallback(response) {
    if (response.status === 'connected') {
      getUserData();
    }
  }

  function facebookLogin() {
    FB.login(function(response) {
      if (response.authResponse) {
        getUserData();
      } else {
        document.getElementById("status").innerText = "Login cancelled";
      }
    }, {scope: 'public_profile,email'});
  }

  function getUserData() {
    FB.api('/me', {fields: 'id,name,email,picture'}, function(response) {
      document.getElementById("status").innerHTML =
        "Welcome <b>" + response.name + "</b><br>Email: " + response.email;
      console.log(response);
    });
  }
</script>

</body>
</html>
