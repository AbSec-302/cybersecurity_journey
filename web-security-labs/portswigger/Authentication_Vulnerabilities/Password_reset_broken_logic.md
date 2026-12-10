## Lab: Password reset broken logic

- **Vulnerability:** Broken access control via parameter manipulation.

- **Payload/Technique:**
  - Parameter manipulation: Removing the temp-forget-password-token parameter entirely from the URL and the request body while altering the username field to the victim's account (carlos). 

- **What I did:** I triggered a password reset for my own user [wiener] and accessed the reset link via the provided email client. I intercepted the final password submission request 
  - [POST /forgot-password] using Burp Suite and sent it to Burp Repeater. I discovered that if I deleted the temp-forget-password-token from both the URL and the body, the server completely
  - skipped the token check but still processed the request. I changed the hidden -username- parameter from wiener to carlos, typed a new password, and sent the request. The server skipped the
  - token check, allowing me to log into carlos's account and solve the lab. 

- **Why it worked:** The backend code contained a critical logical flaw: it only validated the temporary reset token if the token parameter was present in the incoming request. Because there was
  - no mandatory check forcing the token to exist and match the user session, removing the parameter entirely bypassed the security check. The application then blindly trusted the username parameter
  - to decide whose password to overwrite. 

- **Key concept:** 
  - Trusting client-side parameters: Application must never rely on hidden client-side form fields (like a username string) to identify the target account during a sensitive change.
  - Improper parameter validation: Security controls must fail closed. If a vital security identifier like a token is completely missing from a request, the server must automatically reject the
  - transaction instead of proceeding.

- **Real world relevance:** Developers often build multi-step password resets where the token is validated on step one (viewing the form), but step two (submitting the form) incorrectly assumes the user
  - is legitimate. In the real world, missing validation checks on submission endpoints let attackers arbitrarily rewrite passwords for any high-value target or administrator just by tweaking the username
  - in a proxy tool.
