##LAB: Unprotected Admin Functionality
- **Vulnerability:** Broken Access Control
- **What I did*:* robots.txt revealed hidden admin path
- **Key concept:** Security through obscurity fails. If a path exist and has no authentication protecting it, anyone who finds it has full access.
- **Real world:** Always check robots.txt during recon on bug bounty targets or penetration tests

## LAB: Unprotected admin functionality with unpredictable URL
- **Vulnerability:** Broken Access Control via application disclosure
- **What I did:** I review the lab home page's source using my web browser's developer tools amd observe that it contains some JavaScript that 
   discloses the URL of the admin panel. I load the admin panel and deleted the user carlos
- **Key concept:** Security through obscurity is not security: Hiding an admin panel behind a random URL fails if the  server does not verify user roles,
   especially when client-side JavasScript leaks the path 
- **Real world:** Developers often hide internal dashboards or debug tools behind unlinked URLs without adding login checks. Attackers find these paths
   by inspecting frontend JavaScript bundles or public code repositories o gain admin access

## LAB: User Role Controlled By Request Parameter
- **Vulnerability:** Broken Access Control via Forgeable Cookie
- **What I did:** Changed 'Admin=false' to 'Admin=true' in cookie
- **Key concept:** Server trusted client-supllied cookie without server-side verification lead to broken access control
- **Real world:** Always check cookies and parameters after login for privilage-related value


## LAB: User ID controlled by request parameter, with unpredictable user IDs
- **Vulnerability:** Horizontal privilage escalation vulnerability on the user account page
- **What I did:** I found a blog post by carlos, clicked on it, observed that the URL contains his user ID and made a note of that ID. I then logged in
   using the supplied credentials and access my account page, changed the 'id' parameter to the saved user ID. Retrieved and submit the API key
- **Key concept:** IDOR(Insecure Direct Object Reference) with GUIDs. Random user IDs (UUIDs/GUIDs) prevent simple guessing, but the app is still
   vulnerable to horizontal privilege escalation if those IDs leak elsewhere and the server skips authorization checks
- **Real world:** Apps frequently use random UUIDs for profiles, invoice, or files without verifying ownership on the backend. When those IDs appear in 
   public links or comments, attackers swap them into API request to steal private data


## LAB: User ID controlled by request parameter with password disclosure

- **Vulnerability:** Vertical privilege escalation via IDOR and sensitive data exposure
- **What I did:** I logged in using the supplied credentials and accessed my user account page. I changed the id parameter in the URL to administrator,
   intercepted the response in Burp Suite, and found the administrator's password prefilled in the HTML source. I then logged in as the administrator
   and deleted the user carlos.
- **Key concept:** IDOR combined with sensitive data exposure. Allowing users to manipulate an ID parameter without authorization checks lets attackers
   access other accounts, and prefilling plaintext passwords in HTML fields exposes credentials to anyone who inspects the source code.
- **Real world:** Legacy admin panels and profile settings pages sometimes prefill password fields in HTML to make account updates easier for users.
   When combined with missing access controls on user IDs, attackers can enumerate admin accounts, read their passwords in the page source, and take over the application.
