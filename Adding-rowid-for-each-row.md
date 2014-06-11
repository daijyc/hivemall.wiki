```sql
CREATE TABLE xxx
AS
SELECT 
  regexp_replace(reflect('java.util.UUID','randomUUID'), '-', '') as rowid,
  *
FROM
  ..;
```

Another option to generate rowid is to use row_number(). 
However, the query execution would become too slow for large dataset because the rowid generation is executed on a single reducer.
```sql
CREATE TABLE xxx
AS
select 
  row_number() over () as rowid, 
  * 
from a9atest;
```