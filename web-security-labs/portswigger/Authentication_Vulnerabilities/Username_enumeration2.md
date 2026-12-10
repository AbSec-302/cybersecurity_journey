## Lab: Username enumeration via subtly different responses

- **Vulnerability:** Username enumeration and password brute-force attacks via Response timing + IP-based brute-force protection

- **What I did:** I captured the login /post request in Burp and sent it to intruder.I discovered that the login endpoint supports the [X-Forwarde-For] header,
  - allowing me to bypass IP rate limits using a Pitchfork attack that cycled IPs via a numbers list. I set te password field to a 100-character string and a
  - username dictionary attack, monitoring the Response completed completed timestamps. One username consistently caused a significantly longer delay. I then use
  - that valid username and rean a second Pitchfork attack to brute-force the password list until i caught a 302 redirect.

- **Why it worked:** The backend application handles password verification sequentially. When a non-existent username is submitted, the code immediatly breaks and
  - returns an error. When a valid username is provided, the application proceeds to execure a heavy, resource-intensive hashing algorithm (like hmd5sum) on the
  - password. Sending a massively inflated 100-character string forced the hashing function to spin longer on valid username, magnifying the timing difference
  - into a clear side-channel

- **Key concept:** Cryptograpic timing attacks and header-based IP spoofing. Multi-tenant web architectures often rely on upstream headers like [X-Forwared-For]
  - to track client IPs, but failing to validate these headers allows trivial IP spoofing. Furthermore, authentication logic must use constant-time operations;
  - any branch in code logic skips heavy cryptographic processes for invalid users leaks whether an account exists based purely on server latency

- **Real World:** Production web applications frequently isolate password verification behind an existing-user check to save server CPU cycles. Attackers exploit
  - this design by using automated timing analysis scripts over thousands of requests to map out corporate internal user directories. They combine this with header
  - manipulation to effortlessly dodge basic WAF(Web Application Firewall) rate limits.
