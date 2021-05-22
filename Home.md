Welcome to the pwned-search wiki!

Pwned Passwords are more than half a billion passwords which have previously been exposed in data breaches. Each password is stored as a SHA-1 hash of a UTF-8 encoded password.
In order to protect the value of the source password being searched for, only the first 5 characters of a SHA-1 password hash to be passed to the API.
```
GET https://api.pwnedpasswords.com/range/{first 5 hash chars}
```
When a password hash with the same first 5 characters is found in the Pwned Passwords repository, the API will respond with an HTTP 200 and include the suffix of every hash beginning with the specified prefix, followed by a count of how many times it appears in the data set. 

The Python code file `pwned.py` takes user password as argument and returns how many times it found the password in the pwned database, 0 means the password is not in the database.

https://haveibeenpwned.com/