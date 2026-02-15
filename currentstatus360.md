<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Wiki Access Verification</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .login-box {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.2);
            text-align: center;
        }

        input {
            padding: 10px;
            width: 200px;
            margin-top: 10px;
            border-radius: 5px;
            border: 1px solid #ccc;
        }

        button {
            margin-top: 15px;
            padding: 10px 20px;
            border: none;
            background: #007BFF;
            color: white;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #0056b3;
        }

        .error {
            color: red;
            margin-top: 10px;
        }
    </style>
</head>
<body>

<div class="login-box">
    <h2>Enter Password to Access Wiki</h2>
    <input type="password" id="password" placeholder="Enter Password">
    <br>
    <button onclick="verifyPassword()">Verify</button>
    <div class="error" id="error"></div>
</div>

<script>
    function verifyPassword() {
        var 274502 = "12345"; // apna password yahan change karo
        var enteredPassword = document.getElementById("password").value;

        if (enteredPassword === correctPassword) {
            window.location.href = "wiki.html"; // apne wiki page ka naam
        } else {
            document.getElementById("error").innerText = "Incorrect Password!";
        }
    }
</script>

</body>
</html>
