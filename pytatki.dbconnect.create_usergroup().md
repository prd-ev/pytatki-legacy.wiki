# v1.0.1
[`create_usergroup()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L24) - This function adds new usergroup to the database and returns its id
```
create_usergroup(
    conn,
    name,
    description,
    parent_id='0')
```
- `conn` - connection used to add new record ([pytatki.dbconnect.connection](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection))
- `name` - name of the usergroup
- ` description` - description of the usergroup
- `parent_id` - it is possible to create group in usergroup
# Examples
```
import pytatki
_, conn = pytatki.dbconnect.connection()
conn.begin()
create_usergroup(conn, "testgroup", "Testing group")
conn.commit()
_.close()
conn.close()
```
## See also
[pytatki.dbconnect.connection()](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)