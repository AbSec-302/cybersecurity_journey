## Lab: File path traversal, simple case
- **Vulnerability:** Path travesal vulnerability in the display of product image
- **Payload** ../../../etc/passwd
- **Technique:** Intercept and modify the request that fetches a product image using burp suite
- **What I did:** Used burp suite to intercept the request that fetches a product image and modify the [filename] parameter, giving it the value of the payload above
- **Why it worked:** Direct concatination: The backend code appends user-supplied parameters [filename] directly onto the base directry path due to Lack of validation
- **Real world relevance:** In the real world, path taversal vulnerabilities allow attackers to steal sensitive data, expose source code, and take over servers. While 
labs often use /etc/passwd as a safe proof-of-concept, real world attackers target much mire damaging files to compromise entire organizations 
