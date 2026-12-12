## Lab: Password reset broken logic

- **Vulnerability:** Password reset poisoning via [X-Forwarded-Host] header manipulation

- **Payload/Technique:**
  - Header injection: Adding [X-Forwarded-Host: YOUR-EXPLOIT-SERVER-ID.exploit-server.net] to the password reset request while targeting username=carlos. 

- **What I did:** 
  - I examined the password reset mechanism by triggering an email of my own account. I noticed the applicaion generates a dynamic link containing a unique token.

  - I intercepted the [POST /forgot-password] request in Burp Suite and sent it to Burp Repeater.

  - I added the [X-Forwarded-Host] header, setting its value to my exploit server URL, changed the target username to [carlos], and sent the request.

  - Carlos automatically clicked the poisoned link in his email, which forced his browser to send his secret token directly to my exploit server logs.

  - I retrieved his to token from the log, substituted it into a valid password reset URL in my browser, changed his password and logged into his account.


- **Why it worked:** 
  - The web applications relies on intermediate servers (middleware) to handle traffic and dynamically builds the password reset link using the domain name provided
   in the HTTP headers. Because the backend implicitly trusted the client supplied [X-Forwarded-Host] header without verifying it against a safe list of approved domains,
   it blindly generated a reset link pointing straight to an attacker-controlled server.

- **Obstacle faced:** The [X-Forwarded-Host] header was completely new to me, so I had to learn how it functions to understand the exploit:
  
  - What it is: In modern networks, a website often sits behind a proxy or load balancer. When a request passes through, the proxy uses the [X-Forwarded-Host] header to
   tell the backend server, "Hey, this is the original website destination the user was trying to reeach." 

  - The Problem: Because the backend server reads this header to build email link dynamically (e.g., https://[Header_value/forgot-password?token=...), changing the
   header forces the server to build a completely real token but wrap it inside a malicious link pointing to my exploit server.
- **Key concept:**
  
  - Host Header Poisoning: Applications should never use untrusted HTTP request headers (like [Host] or [X-Forwarde-*]) to construct absolute URLs in sensitive communications like emails.
  
  - Implicit Trust of Middleware Inputs: Just because a header is injected or altered by a reverse proxy or load balancer doesn't mean the value itself is safe. Every piece of input
   coming from the client side must be validated.


- **Real world relevance:** Many companies use third-party cloud platforms, reverse proxies, or content delivery networks (CDNs) that automatically process forwarding headers. If a
  developer uses baseic setup configurations without locking down permitted hostnames, attackers can weaponize password reset systems to steal account access tokens from employees,
  executives, or customers completely invisibly. 
