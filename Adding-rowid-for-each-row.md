```sql
CREATE TABLE xxx
AS
SELECT 
  reflect("java.util.UUID", "randomUUID") as rowid, *
FROM
  ..;
```