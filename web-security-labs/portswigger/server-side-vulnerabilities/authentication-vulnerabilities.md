## Lab: Username enumeration via response timing
- **Vulnerability:** Timing-based username enumeration
- **Technique:** 
  - Identified valid username via consistently longer response time (sent 100-char password to maximize timing difference)
  - Brute-forced password using sniper attack
- **What I did:** Enumerate the username using burp intruder's sniper attack, then brute force the password with same tool and attack type
- **Why it worked:** Valid usernames trigger actual password hash comparison (slower).
- **Key concept:** Timing differences reveal information even when responses look identical.

## Lab: 2FA Simple Bypass
- **Vulnerability:** 2FA bypass via direct URL navigation
- **Attack:** Logged in with valid credentials, skipped 2FA page by navigating directly to /my-account
- **Root cause:** Application granted full session after password verification without enforcing 2FA completion
- **Fix:** Implement half-authenticated session state after password step. Only upgrade to full session after 2FA code verified.
- **Bug bounty impact:** Complete authentication bypass — attacker with stolen credentials can access account without needing 2FA code
