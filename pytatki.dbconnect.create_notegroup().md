# v1.0.1
[`create_notegroup()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L94) - creates new notegroup in usergroup and returns its id
```
create_notegroup(
    conn,
    name,
    idusergroup,
    parent_id='0')
```
- `conn` - connection used to insert data into DB
- `name` - name of notegroup
- `idusergroup` - id of usergroup
- `parent_id` - id of parent node (default 0 - root notegroup)
## Affected tables
- `notegroup`
- `usergroup_has_notegroup`
# Examples
```python
import pytatki

_, conn = pytatki.dbconnect.connection()
notegroup_id = pytatki.dbconnect.create_notegroup(conn, "Test1", 1, parent_id='1')
conn.commit()
_.close()
conn.close()
print(notegroup_id)
```
## See also
- [`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)