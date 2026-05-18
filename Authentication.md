<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Authentication</h1>
<h2>Overview</h2>
<p>The system uses a fully CSV-based authentication system — no external database or Firebase required. All user data is stored in <code>user_registration_data.csv</code>.</p>
<hr>
<h2>Registration (signup.py)</h2>
<ol>
<li>User fills in first name, last name, username, email, phone, date of birth, gender, and password</li>
<li>Validators check:
<ul>
<li>Valid email format</li>
<li>Valid Indian phone number (10 digits)</li>
<li>Strong password (min 8 chars, uppercase, lowercase, digit, special character)</li>
</ul>
</li>
<li>Password is hashed using <strong>SHA-256</strong> (hashlib) before storage — never stored in plain text</li>
<li>An OTP is generated and sent to the user's email</li>
<li>User is redirected to the OTP verification page</li>
</ol>
<hr>
<h2>Login (login.py)</h2>
<ol>
<li>User enters email and password</li>
<li>Password is hashed and compared against the stored hash in the CSV</li>
<li>On match, an OTP is generated and sent to the user's email</li>
<li>User is redirected to OTP verification</li>
</ol>
<hr>
<h2>OTP Verification (otp_verify.py)</h2>
<p>The OTP system handles three flows:</p>

Flow | Trigger | Action on success
-- | -- | --
Login | After successful password match | Redirect to dashboard
Email change | User requests email update in Settings | Update email in CSV
Password change | User requests password update in Settings | Update hashed password in CSV


<p>This file is gitignored and never pushed to GitHub.</p></body></html><!--EndFragment-->
</body>
</html>