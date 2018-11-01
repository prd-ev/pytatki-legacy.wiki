# v1.0.1
[`create_note()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L150) - creates note and returns its id. It also creates action about it.
```
create_note(
    conn,
    value,
    title,
    note_type_id,
    user_id,
    notegroup_id,
    status_id)
```
- `conn` - connection used to insert data into the DB
- `values` - content of the note
- `title` - name of the note
- `note_type_id` - type of note
- `user_id` - id of owner
- `notegroup_id` - id of notegroup, in which note is located
- `status_id` - status of note
## Affected tables
- `note`
- `action`
## See also
- [`pytatki.dbconnect.connection()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.connection)
- [`pytatki.dbconnect.create_action()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.create_action())
- [`pytatki.dbconnect.create_status()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.create_status())
- [`pytatki.dbconnect.create_note_type()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.create_note_type())