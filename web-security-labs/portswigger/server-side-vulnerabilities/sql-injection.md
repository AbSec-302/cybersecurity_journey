## Lab: SQL injection in WHERE clause allowing retrieval of hidden data
- **Vulnerability:** SQL injection in category filter
- **Payload:** ' OR 1=1---
- **What it did:** Closed the string, added always-true condition, commented out release filter
- **Key concept:** Unparameterized user input inserted directly into SQL query allows attacker to manipulate query logic

## Lab: SQL injection login bypass
- **Vulnerability:** SQL injection in login function
- **Payload:** administrator'-- in username field
- **What it did:** Closed the username string, commented out password verification entirely
- **Key concept:** Attacker can bypass authentication completely by injecting into login queries
- **Real world impact:** Full account takeover without knowing the password
