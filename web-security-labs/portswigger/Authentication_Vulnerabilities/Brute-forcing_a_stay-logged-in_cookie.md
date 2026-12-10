## Lab: Brute-forcing a stay-loogged-in cookie

- **Vulnerability:** Brute-forcing vulnerability in Stay-logged-in cookie
                                                                  
- **Payload/Technique:** 
  - cookie format: base64(usernamer:md5(password))
  - Payload Processing rule chain: Hash MD5 -> Add prefix [carlos] -> Encoding-- Base64-encode


- **What I did:** With Burp running, I Login to the account that was issued to me making sure remember me is selctted. I investigated the Stay-looged-incookie,
  - and noticed that it is the combination of my username and passwor with a column like this [username:password] the password is hashed using MD5 hashing algorithm
  - without a salt and the whole cookie is encoded in base64-encoding. I logged out from my account and send the most recent [GET /my-account?id=wiener] request to
  - Burp Intruder while also highlighting the stay-logged-in cookie parameter. Doing so automatically added the stay-logged-in cookie as a payload, I pasted the
  - password list to the payload selecting sniper attacker. Under Payload Processing, I added the following rules in order. These rules will be applied ssequentially
  - to each payload before the request is submitted:
    * Hash: [MD5]
    * Add prefix: [carlos:]
    * Encode: [Base64-encode]
  - As the update email button is only displayed wen you access the My-account page in an authenticated state, I use it presence or absence as my signal to whether
  - I've successfully brute-forced the cookie, by adding it to grep match rule. I changed the Id parameter in the request url to [carlos] instead of [wiener]. After
  - the attack is finished the automatically got solved

- **Why it worked:** The application uses "MD5" a fast unsalted hash, which make it brute-forceable at high speed (you can test millions of guesses per second) and
  - means two identical passwords always produce the identical has, with no random "salt" value making each one unique.

- **Key concept:** 
  - Security Through Obscurity failing: Encoding sensitive information in Base64 doesn't provide any actual security; it's just different way of formatting data that
    - anyone can decode.
  - Predictable Token Generation: Long-term "Remember me" cookies shoulld never be built out of static user data like username or password hashes, because once an
    - attacker figures out the pattern, the whole authentication system breaks. 

- **Obstacle faced:**  I ran into one main blocker, my test payloads were failing because I forgot to include the colon (:) inside my Burp Intruder prefix rule, which generated usernamehash instead of
  - username:hash. Once I added the colon, the format was correct and the exploit went through.

- **Real world relevance:** This lab demonstrates a massive risk in real-world web applications where session tokens are poorly designed. If a site creates
  - persistent cookies using predictable formulas, any attacker can sign up for a free account, reverse-engineer how their own cookie is made, and instantly
  - generate valid login tokens to take over any other user's account just by knowing their username. To prevent this, modern platforms use a split-token
  - approach with cryptographically secure, random values that are safely hashed on the database side.
