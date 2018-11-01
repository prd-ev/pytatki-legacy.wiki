# v1.0.1
[`remove_note()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L77) - moves note to trash and creates new action on note about it
```
remove_note(
    conn,
    idnote,
    iduser)
```
- `conn` - connection used to edit data
- `idnote` - note to remove
- `iduser` - author of action
# Example
```python
import pytatki

_, conn = pytatki.dbconnect.connection()
pytatki.dbconnect.remove_note(conn, 1, 1)
conn.commit()
_.close()
conn.close()
```
## See also
[`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)
```