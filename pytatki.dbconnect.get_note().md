# v1.0.1
[`get_note()`](https://github.com/PRD-ev/pytatki/blob//pytatki/dbconnect.py#L48) - returns json with information about note; it returns `False` if given data aren't valid
```
get_note(
    id_note,
    id_user)
```
- `id_note` - id of note
- `id_user` - these needs to be passed to verify if user has access to note
# Examples
```
import pytatki
note = pytatki.dbconnect.get_note(1, 1)
if note:
   print(note)
else:
   print("You have no access")
```
## See also
[`pytatki.dbconnect.has_access_to_note()`](https://github.com/PRD-ev/pytatki/wiki/pytatki.dbconnect.has_access_to_note)