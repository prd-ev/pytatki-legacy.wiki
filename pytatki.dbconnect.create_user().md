# v1.0.1
[`create_user()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L140) - create new user and return its id
```
create_user(
    conn,
    login,
    password,
    email,
    status_id)
```
- `conn` - connection used to insert data into the DB
- `login` - login of the user
- `password` - password of the user, it will be hashed
- `email` - email of the user
- `status_id` - status of user
## Affected tables
- `user`
# Example
```python
import pytatki

_, conn = connection()
user_id = pytatki.dbconnect.create_user(conn, "awesomeGuy", "12345", "awe@so.me", 1)
conn.commit()
_.close()
conn.close()
print(user_id)
```
## See also
[`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)