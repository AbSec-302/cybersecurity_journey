## Lab: Remote code execution via web shell upload
- **Vulnerability:** Unrestricted file upload leading to RCE
- **Attack chain:** Logged in → uploaded PHP web shell as avatar → accessed uploaded file via GET request → server executed PHP and returned file contents
- **Payload:** <?php echo file_get_contents('/home/carlos/secret'); ?>
- **Root cause:** Server stored and served uploaded files without validating file type or content
- **Key concept:** If a server executes uploaded files rather than just serving them, an attacker can upload server-side code and achieve Remote Code Execution
- **Lesson learned:** Trust your output. The secret was retrieved on the first successful attempt — recognize when an exploit has worked.

## Lab: Web shell upload via Content-Type restriction bypass
- **Vulnerability:** Prevent the upload of unexpected file types, but relies on checking user-controllable input to verify this
- **Attack chain:** Logged in → uploaded PHP web shell as avatar → Intercept the POST request used to submit the file and send it to Repeater → Modify the Content-Type from [appliction/x-php] to [image/jpeg] → accessed uploaded file via GET request → server executed PHP and returned file contents
- **Payload:** <?php echo file_get_contents('/home/carlos/secret'); ?>
- **Root cause:** Server stored and served uploaded files by relying on user-controllable input for file type or content validation
- **Key concept:** If a server executes uploaded files rather than just serving them, an attacker can upload server-side code and achieve Remote Code Execution
- **Lesson learned:** Trust your output. The secret was retrieved on the first successful attempt — recognize when an exploit has worked.
