[`connection()`](https://github.com/PRD-ev/pytatki/blob/release/1.0/pytatki/dbconnect.py#L11) - This function returns cursor and connection objects used later to operate on database
```
connection(
    host=CONFIG['DATABASE']['DB_HOST'],
    user=CONFIG['DATABASE']['DB_USER'],
    password=CONFIG['DATABASE']['DB_PASSWORD'],
    db=CONFIG['DATABASE']['DB_NAME'],
    charset='utf8mb4',
    cursorclass=pymysql.cursors.DictCursor)
```
Example:
```
import pytatki
con, conn = pytatki.dbconnect.connection()
con.execute("SELECT * FROM note")
con.close()
conn.close()
```