List related (similar) articles for each article.

# Preparation
```sql
delete jar ./tmp/hivemall.jar;
add jar ./tmp/hivemall.jar;

source ./tmp/define-all.hive;
```

# Extract clusters
```sql
--set hivevar:min_cluster_size=5;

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
-- having size(rowids) > ${min_cluster_size}
;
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

# Evaluation (optional step)
Calculate cosine similarity for each related article
```sql
create table news20_related_articles_with_simlarities
as
select
  rowid, 
  collect_all(similar_article) as similar_articles
from (
select
  t1.rowid, 
  concat(t1.related_article, ":", cosine_sim(o1.features, o2.features, false)) as similar_article
from (  
  select
    rowid,
    related_article
  from
    news20_similar_articles 
    LATERAL VIEW explode(related_articles) t AS related_article
) t1
JOIN news20mc_train o1 ON (t1.rowid = o1.rowid)
JOIN news20mc_train o2 ON (t1.related_article = o2.rowid)
) t2
group by rowid;
```