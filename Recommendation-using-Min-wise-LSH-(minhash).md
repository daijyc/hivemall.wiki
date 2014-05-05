List related (similar) articles for each article.

# Preparation
```sql
delete jar ./tmp/hivemall.jar;
add jar ./tmp/hivemall.jar;

source ./tmp/define-all.hive;
```

# Extract clusters
```sql
set hivevar:min_cluster_size=5;

create or replace view news20_cluster
as
select
  clusterId, 
  collect_set(rowid) as rowids
from (
  select 
    minhash(rowid, features) as (clusterId, rowid)
  from 
    news20mc_train
) t
group by clusterId
having size(rowids) > ${min_cluster_size};
```

# Get recommendations
```sql
create table news20_assign
as
select
  rowid,
  clusterid
from 
  news20_cluster
  LATERAL VIEW explode(rowids) t AS rowid;

create table news20_similar_articles
as
select
  l.rowid,
  collect_set(r.rowid) as related_articles
from
  news20_assign l 
  LEFT OUTER JOIN
  news20_assign r
     ON (l.clusterid = r.clusterid)
where 
  l.rowid != r.rowid
group by
  l.rowid
order by
  rowid
--limit 100
;
```