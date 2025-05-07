# Emails
Emails will be sent via googles SMTP server.
- [python docs](https://docs.python.org/3/library/email.examples.html)
- [fastapi-mail](https://www.geeksforgeeks.org/sending-email-using-fastapi-framework-in-python/)
- [gmail api](https://mailtrap.io/blog/python-send-email-gmail/)

# Login
Login will be set up with JWT and expanded to SSO in future.
- [fastapi JWT](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/)

# Logging
Logging will be done to the console. CRUD will log to a file. Web requests will log to a file.
- [multi file logging](https://stackoverflow.com/questions/11232230/logging-to-two-files-with-different-settings)
- [python logging docs](https://docs.python.org/3/library/logging.html)
- [logging guide](https://realpython.com/python-logging/)

# Database
A database in a file is better suited to this application as it is small scale and low cost, therefore a full mysql or postgres database is too big. SQLite3 will be used as a database instead
- [sqlite docs](https://www.sqlite.org/)
- [sqlite3 python library](https://docs.python.org/3/library/sqlite3.html)
- [sqlite guide](https://www.geeksforgeeks.org/python-sqlite/)

