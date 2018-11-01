# v1.0.1
[`notegroup_empty()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L105) - returns True if notegroup is empty, else False
```
notegroup_empty(
    conn,
    idnotegroup)
```
- `conn` - connection to DB
- `idnotegroup` - notegroup to check
# Examples
```python
import pytatki

_, conn = pytatki.dbconnect.connection()
if pytatki.dbconnect.notegroup_empty(conn, 1):
    print("notegroup empty")
```