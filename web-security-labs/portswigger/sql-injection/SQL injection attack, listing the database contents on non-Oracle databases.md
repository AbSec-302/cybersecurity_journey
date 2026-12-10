
*Vulnerability: SQL injection UNION attack
*Payload: ' UNION SELECT table_name, NULL FROM infomation_schema.tables--
          ' UNION SELECT column_name, NULL FROM information_schema.columns WHERE table_name = 'users_ezsooh'--
          ' UNION SELECT username_cqghea, password_frdpol FROM users_ezsooh--
*What I did: Confirmed 2 columns, found string-compatible column (all columns), used the first payload to display the column with the table names on the infomation_schema table and found the table with users credentials. used the second column to display the columns on the table users_ezsooh, and finally used the last payload to get the admin's username and password
*Why it worked: Most databases (except oracle) have a set of view called information schema
*Key concept: In real engagements you’re never given table or column names. Use information_schema to enumerate the database structure — first find table names, then column names, then extract the data.
