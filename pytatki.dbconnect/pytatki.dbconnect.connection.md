# v1.0.1

[`connection()`](https://github.com/PRD-ev/pytatki/blob/master/pytatki/dbconnect.py#L11) - This function returns cursor and connection objects used later to operate on database
```
connection(
    host=CONFIG['DATABASE']['DB_HOST'],
    user=CONFIG['DATABASE']['DB_USER'],
    password=CONFIG['DATABASE']['DB_PASSWORD'],
    db=CONFIG['DATABASE']['DB_NAME'],
    charset='utf8mb4',
    cursorclass=pymysql.cursors.DictCursor)
```
---
Sometimes functions needs connection as argument. That means they will modify data in DB. That is used to allow to call more function in one transaction, what we really suggest.
***

# Example:
```
import pytatki
con, conn = pytatki.dbconnect.connection()
con.execute("SELECT * FROM note")
con.close()
conn.close()
```