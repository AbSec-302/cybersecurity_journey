## Lab: SQL injection UNION attack, determining number of columns

- **Vulnerability:** SQL injection in product category filter — results returned directly in response
- **Payload:** 
  - ' UNION SELECT NULL--
  - ' UNION SELECT NULL,NULL--
  - ' UNION SELECT NULL,NULL,NULL--
- **What I did:** Intercepted the category filter request in Burp, injected UNION SELECT with increasing NULL values until the error disappeared, confirming the column count
- **Why it worked:** UNION requires exact column count match between the original query and injected query. NULL works as a placeholder since it's compatible with any data type.
- **Key concept:** This is always step one before any UNION-based data extraction — you must know column count before retrieving real data
- **Real world relevance:** First reconnaissance step in exploiting any UNION-based SQLi vulnerability on a real target
- **Database specific syntax** On Oracle, every [SELECT] query must include the FROM keyword and specify a valid table which is why we use [dual, a built-in table] for this purpose
  - 'UNION SELECT NULL,NULL FROM DUAL--
