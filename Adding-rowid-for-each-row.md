```sql
add jar $HIVE_HOME/lib/hive-contrib-0.12.0.jar;
CREATE TEMPORARY FUNCTION row_sequence as 'org.apache.hadoop.hive.contrib.udf.UDFRowSequence'; 
```

```sql
CREATE TABLE xxx
AS
SELECT row_sequence() as rowid, *
FROM (
  SELECT ..
) t;
```