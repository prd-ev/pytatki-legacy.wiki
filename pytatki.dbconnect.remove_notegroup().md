# v1.0.1
[`remove_notegroup()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L112) - if notegroup is empty removes it and return True, else returns False
```
remove_notegroup(
    conn,
    idnotegroup)
```
- `conn` - connection used to modify data in DB
- `idnotegroup` - notegroup to delete
## Affected tables
- `notegroup`
- `usergroup_has_notegroup`
# Examples
```python
import pytatki

_, conn = pytatki.dbconnect.connection()
success = pytatki.dbconnect.remove_notegroup(conn, 1)
conn.commit()
_.close()
conn.close()
if success:
    print("removed")
```
## See also
- [`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)