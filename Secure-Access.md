I don't have signup/login.  Rather, I have a password that I'll change every once in awhile.  I'll store the hash within the .env file.  This way, the password will not be exposed in the code.

When changing the password, run Python3 in Terminal:  
```
from werkzeug.security import generate_password_hash
hashed_password = generate_password_hash('new_password')  
```
Copy the value returned to hashed_password into the HASHED_PASSWORD attribute within the .env file.