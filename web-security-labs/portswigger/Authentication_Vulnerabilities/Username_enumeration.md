## Lab: Username enumeration via subtly different responses
- **Vulnerability:** Username enumeration and password brute-force attacks via inconsistent error messages.

- **What I did:** I captured the login /post request in Burp and sent it to intruder. I ran a username dic attack using the candidate list,
  - utilizing the Grep-Extract feature to monitore the application's "Invalid username or password." error message. By sorting the extracted result,
  - I identified a valid username because its response contained a subtle typo (a missing period and a trailing space). I then use that username
  - and ran a second intruder sniper attack against the password field to find the correct credential via a 302 redirect response. 

- **Why it worked:** The backend code used slightly different conditional pathhs or string variables to handle a non-existent user versus a valid
  - user with an incorrect password. Because these two logical paths did not output an identical string down to the exact character, the applicaation
  - accidentally confirmed the username's validity.
 
- **Key concept:** Subtle behavioral discrepancies in autentication endpoints. Authentication mechanisms must return completely identical responses—including
  - status code, text content, formatting, whiitespace and processing times—regardless of whether the input username exists.

- **Real World:** Development teams often intend to use generic error messages, but minor code changes or distinct backend verification functions can accidentally
  - introduce variations like a trailing space. Attackers scan corporate login portals, password reset flows, and registration APIs for this exact anomalies to
  - harvest active corporate credentials.
