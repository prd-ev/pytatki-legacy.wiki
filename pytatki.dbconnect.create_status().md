# v1.0.1
[`create_status()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L124) - create new status and return its id. It's an admin-tool to customize logic of the application. It can be used when you like to i.e. hide some record, but not to remove it. In some cases you will need to the edit existing functions.
```
create_status(
    conn,
    name,
    description)
```
- `conn` - connection used to insert data into DB
- `name` - name of the status
- `description` - description of the status
## Affected tables
- `status`
# Examples
```python
import pytatki

_, conn = pytatki.dbconnect.connection()
hide_id = pytatki.dbconnect.create_status(conn, "hidden", "Note is hidden and only creator can see it")
conn.commit()
_.close()
conn.close()
```
## See also
[`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)