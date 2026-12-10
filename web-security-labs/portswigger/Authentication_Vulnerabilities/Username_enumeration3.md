## Lab: Username enumeration via account lock 

- **Vulnerability:** Username enumeration + account locking with logic flaw

- **What I did:** Intercepted the login /post request with burp and sent it to intruder,using sniper attack i pasted a manually
  - repeated username list (5x each) which consecutively repeated login attempts on each username five times and triggered the 
  - [You have made too many login attempt] error message on the valid username. I took note of this username and created a new
  - burp intruder attack, set the username parameter to the username I identified and add a payload position to the password
  - parameter, started the attack. conveniently  the password is at the beginning of the payload, I identified it using a
  - 302 status code. after that I waited for a little minute for account lock to reset then login using the username & password 
  - I identified.

- **Key concept:** Lockout mechanisms are only as strong as their detection logic, and timing/sequencing of attack tooling
  - matters as much as the payloads themselves.

- **Real world relevance:** Username enumeration combined with weak lockout logic shows up in real applications(login forms,
  - forgot-password flows account creation checks all commonly leak this same signal) attackers use these signals and error
  - messages to hijack valuable credentials.

- **Obstacle faced:** Cluster bomb + NULL payloads cycles through the full username list once per inner iteration rather than
  - repeating one username consecutively, so lockout never triggered across 2 days of attempts. Fixed by switching to sniper with
  - a manually repeated username list (5x each) to guarantee consecutive failed attempts.

- **Limitation of the lab's convenience:** Correct password happened to sit at the start of the candidate list, so brute-forcing
  - it didn't trigger the lockout before success. In a real scenario where the password could be anywhere in the long list,
  - lockout would bury the correct attempt inside a wall of "account locked" responses once the threshold is hit.

-**Real world fix for that limitation:** Use Resource pool to cap concurrent requests to 1 and add a delay between requests longer than the lockout cooldown 
  - period, so every attempt lands on a fresh unlocked state. Much slower, but guarantees every password actually gets tested properly.
