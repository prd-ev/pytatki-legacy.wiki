[`has_access_to_note`](https://github.com/PRD-ev/pytatki/blob/release/1.0/pytatki/dbconnect.py#L32) - returns `True` if user of given id has access to note of given id
```
has_access_to_note(
    id_note,
    id_user)
```
# Examples
```
import pytatki

if pytatki.dbconnect.has_access_to_note(1, 1):
    print("You can open it!")
```