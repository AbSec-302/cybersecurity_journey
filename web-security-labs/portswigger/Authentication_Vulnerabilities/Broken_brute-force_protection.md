## Lab: Broken brute-force protection, IP block

- **Vulnerability:** Brute force attack due to a logic flaw in password brute-force protection

- **What I did:** I analyzed the login endpoint and found that the temporary IP block triggers after 3 consecutive failed login attempts, but successfully logging
  - into a valid account (wiener:peter) resets this failure counter. I captured the login /post request in Burp and sent it to intruder. I configured a Pitchfork
  - attack, constructed alternating payload list: the username list alternated between two (carlos) and (wiener), while the password list alternated between two
  - candidate password for carlos and [peter]. This pattern ensured a succesful login occurred every third request, repeatedly resetting te failure counter
  - until carlos's password returned a 302 redirect.

- **Why it worked:** The website keeps track of failed logins for your IP address. However, the developers made a mistake in the code: they programmed it so that
  - any successful login completely clears the failure counter for that IP. Because the server does not check which username is being attacke, a hacker can
  - clear their bad record by logging into a real account after every couple guesses. 

- **Key concept:** Bad logic in rate limiting. Security feature like IP blocking must be smart. If a successful login account A clears the penalties for attacking
  - account B, the protection is completely broken. The counter should track failures per username, or it shouldn't clear the IP history so easily 

- **Real World:** Developers sometimes write custom code to prevent brute-force attacks. They try to be nice to real users who make mistakes by clearing the lock
  - as soon as the user logs in correctly. Attackers exploit this kindness by mixing real accounts they own into their password guessing list to trick the system.
