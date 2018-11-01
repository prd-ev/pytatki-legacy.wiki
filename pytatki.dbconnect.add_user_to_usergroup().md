# v1.0.1
[`add_user_to_usergroup()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L86) - adds user to usergroup and returns id of record in `user_membership`
```
add_user_to_usergroup(
    conn,
    iduser,
    idusergroup)
```
- `conn` - connection used to insert data
- `iduser` - user to add
- `idusergroup` - usergroup
## Affected tables
- `user_membership`
# Examples
```python
import pytatki

_, conn = pytatki.dbconnect.connection()
pytatki.dbconnect.add_user_to_usergroup(conn, 1, 1)
conn.commit()
_.close()
conn.close()
```
## See also
- [`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)
