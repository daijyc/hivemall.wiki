# Create a signature for each article
```sql
create table new20mc_with_signature
as
select
  rowid, 
  bbit_minhash(features, false) as signature
from
  news20mc_train;
```

# kNN brute-force search using b-Bit minhash
```sql
set hivevar:topn=10;

select
  t1.rowid, 
  popcnt(t1.signature, q1.signature) as similarity
from
  new20mc_with_signature t1 
  CROSS JOIN 
  (select bbit_minhash(features,false) as signature from news20mc_test where rowid = 1) q1
order by
  similarity DESC
limit ${topn};
```