## Lab: SQLi attack, querying the database type and version on MySQL and Microsoft
- **Vulnerability:** SQL injection UNION attack
- **Payload:**
  - ' UNION SELECT @@version,NULL#
- **What I did:** Confirmed 2 columns, found string-compatible column (all columns), used the syntax for displaying version on a Microsft or Mysql database with # as comment(Required by Mysql)
- **Why it worked:** @@version is a MySQL/Microsoft system variable that returns the database versuin string. PostgreSQL uses version(), Oracle: v$version
- **Key concept:** remember that each database has it own syntax, try each one when investigating the database type/version
- **Real world relevance;** This flaw lets an attacker sneak a look at the website's technical blueprints, helping them find known bugs to breach the entire server
