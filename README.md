<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Demo Bank Login</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      font-family: Arial, sans-serif;
    }
    .login-card {
      background: #fff;
      padding: 2rem;
      border-radius: 12px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
      width: 100%;
      max-width: 350px;
      text-align: center;
    }
    .login-card h2 {
      margin-bottom: 1.5rem;
      color: #2a5298;
    }
    .form-group {
      margin-bottom: 1rem;
      text-align: left;
    }
    label {
      font-size: 0.9rem;
      color: #333;
    }
    input {
      width: 100%;
      padding: 0.5rem;
      margin-top: 0.3rem;
      border: 1px solid #ccc;
      border-radius: 8px;
      font-size: 1rem;
    }
    button {
      margin-top: 1rem;
      width: 100%;
      padding: 0.75rem;
      background: #2a5298;
      border: none;
      border-radius: 8px;
      color: #fff;
      font-size: 1rem;
      cursor: pointer;
    }
    button:hover {
      background: #1e3c72;
    }
    .footer-text {
      margin-top: 1rem;
      font-size: 0.85rem;
      color: #666;
    }
    .error-message {
      color: red;
      font-size: 0.9rem;
      margin-top: 0.5rem;
      display: none;
    }
    .forgot-link {
      display: block;
      margin-top: 0.8rem;
      font-size: 0.9rem;
      color: #2a5298;
      text-decoration: none;
    }
    .forgot-link:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>
  <div class="login-card">
    <h2>Demo Bank</h2>
    <form id="loginForm">
      <div class="form-group">
        <label for="username">Username</label>
        <input type="text" id="username" placeholder="Enter your username" required>
      </div>
      <div class="form-group">
        <label for="password">Password</label>
        <input type="password" id="password" placeholder="Enter your password" required>
      </div>
      <button type="submit">Login</button>
      <a href="#" class="forgot-link">Forgot Password?</a>
      <p id="errorMessage" class="error-message">Invalid username or password</p>
    </form>
    <p class="footer-text">For demo purposes only</p>
  </div>

  <script>
    const form = document.getElementById('loginForm');
    const errorMessage = document.getElementById('errorMessage');

    form.addEventListener('submit', function(e) {
      e.preventDefault();
      const username = document.getElementById('username').value;
      const password = document.getElementById('password').value;

      // Simple demo check (replace with real authentication in real apps)
      if (username === "demo" && password === "demo123") {
        alert("Login successful! Welcome to Demo Bank.");
        errorMessage.style.display = "none";
      } else {
        errorMessage.style.display = "block";
      }
    });
  </script>
</body>
</html>
