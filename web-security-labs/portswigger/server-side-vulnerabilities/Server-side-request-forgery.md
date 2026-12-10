## Lab: Basic SSRF against the local server
- **Vulnerability:** Server-Side Request Forgery
- **Attack chain:** Intercepted stock check request → sent to Repeater → changed stockApi URL to http://localhost/admin → read HTML for delete endpoint → submitted http://localhost/admin/delete?username=carlos
- **Root cause:** Server made requests to internal URLs on behalf of user input without restriction
- **Key concept:** The server's request comes from localhost, bypassing access controls meant for external users
- **Tool insight:** Repeater shows raw server responses without browser rendering — essential for reading exploitable URLs in HTML responses


## Lab: Basic SSRF against the another back-end system
- **Vulnerability:** Server-Side Request Forgery
- **Attack chain:** Intercepted stock check request → sent to intuder → changed stockApi URL to http://192.168.0.$1$/admin $1$ as my payload → ran a sniper attack to enumerate the actual IP → submitted http://192.168.0.251/admin/delete?username=carlos
- **Root cause:** Server made requests to internal URLs on behalf of user input without restriction
- **Key concept:** The server's request comes from a back-end system, bypassing access controls meant for external users
- **Tool insight:** Repeater shows raw server responses without browser rendering — essential for reading exploitable URLs in HTML responses
