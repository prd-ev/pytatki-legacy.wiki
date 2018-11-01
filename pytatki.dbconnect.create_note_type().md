# v1.0.1
[`create_note_type()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L132) - create new note type and return its id. It's an admin-tool to customize logic of the application. In some cases, you will need to edit some of the existing functions.
```
create_note_type(
    conn,
    name,
    description)
```
- `conn` - connection used to insert data into the DB
- `name` - name of note type
- `description` - description of note type
## Affected tables
- `note_type`
# Examples
```python
import pytatki

_, conn = pytatki.dbconnect.connection()
flashcards_id = pytatki.dbconnect.create_note_type(conn, "flashcards", "Set of flashcards")
conn.commit()
_.close()
conn.close()
```
## See also
[`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)