# v1.0.1
[`note_exists()`](https://github.com/PRD-ev/pytatki/blob/release/1.0/pytatki/dbconnect.py#L61) - checks if note exists
```
note_exists(
    conn,
    idnote)
```
- `conn` - connection used to check
- `idnote` - id of note
# Examples
```
import pytatki
_, conn = pytatki.dbconnect.connection()
if not pytatki.dbconnect.note_exists(conn, 1):
    print("It doesn't exists :c")
_.close()
conn.close()
```
## See also
[pytatki.dbconnect.connection()](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)