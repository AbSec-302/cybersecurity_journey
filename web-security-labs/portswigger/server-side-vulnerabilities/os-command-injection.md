**Vulnerability: OS command injection

Injection point: storeId parameter in stock check POST request
Payload: storeId=1;whoami
Key concept: Application passed user input directly to a shell command without sanitization. Semicolon chains additional commands onto the existing one.
Real world impact: Full server command execution — attacker can read files, create users, download malware, establish persistence.
