# v1.0.1
[`create_action()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L67) - create new action on note i.e. "Edit note 'wild animals'"
```python
create_action(
    conn,
    content,
    iduser,
    idnote)
```
- `conn` - connection used to insert into db
- `content` - action message
- `iduser` - id of author
- `idnote` - target of action
# Examples
```python
import pytatki

_, conn = pytatki.dbconnect.connection()
create_action(conn, "Open note 'wild animals'", 1, 1)
conn.commit()
create_action(conn, "Open note 'wild animals'", 2, 1)
conn.commit()
create_action(conn, "Open note 'wild animals'", 3, 1)
conn.commit()
_.close()
conn.close()

```
## See also
[`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)