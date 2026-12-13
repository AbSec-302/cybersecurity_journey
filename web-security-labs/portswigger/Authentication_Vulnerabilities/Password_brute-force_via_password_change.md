## Lab: Password brute-force via password change

- **Vulnerability:** Information disclosure and brute-force protection bypass via password change logic flaw

- **Payload/Technique:**
  - Logic exploitation: Submitting two mismatched new passwords (new password-1=zira and new-password-2=test) while systematically brute-forcing the current-password
   field for the target user username=carlos.

- **What I did:**
  - I logged into my account and analyzed how the password change feature handles errors.

  - I noticed a major problem: If I enter the wrong current password but two matching new passwords, the account gets locked out for one minute.

  - However, if I enter two different new passwords, the logic changes as follows: If the current password is wrong, it says *Current password is incorrect*. If the current
   password is correct, it says *New passwords do not match*. 

  - I captured this `POST /my-account/change-password` request. ssent it to Burp Intruder, changed the username to `carlos`, and set up mismatched values for the two password
   fields so I would'nt lock his account.

  - Using sniper attack, I brute-forced the `current-password` parameter using the candidate list and tracked the response using a Grep match rule for *"New passwords do not match"*.
   The single request that triggered this error revealed Carlo's actual password.


- **Why it worked:**
  - The application processes input validation checks sequentially but handles the error messages poorly. It validates the correctness of the `current password` before it checks if
   the new passwords match. By intentionally making the new passwords mismatch, I forced the application to give away whether the current password was right or wrong based entirely on
   which error message it returned, while completely dodging the account lockout trigger.
  
- **Key concept:**
  
  - Inconsistent error states: When an application evaluates multiple validation checks, every possible failure path must return an identical generic response. If the error text changes
   based on which specific check failed first, it leaks the internal state of the database validation to the user.

  - Bypassing brute-force limits via alternative endpoints: Developers often heavily protect the main `/login` screen with rate limits or account locking rules but completely forget to
   apply the same brute-force protections to internal account features like `/change-password`. 


- **Real world relevance:** This is a classic example of a business logic flaw often found during real-world penetration tests. Developers frequently implement account-lockout security
  features exclusively on the primary login page. Attackers look for alternative functions that require password verification- such as updating an email, deleting an account, or changing
  a password- to run stealthy brute-force attacks without ever triggering the main login security alarms.
