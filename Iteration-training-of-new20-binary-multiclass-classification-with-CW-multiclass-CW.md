Note: this feature is supported since Hivemall v0.2 (Hive v0.11) or later.

# News20 binary classification with Confidence Weight

## 1st iteration
```sql
use news20;

drop table news20b_cw_model1;
-- SET hive.exec.compress.output=true;
create table news20b_cw_model1 as
select 
 feature,
 cast(voted_avg(weight) as float) as weight,
 cast(avg(covar) as float) as covar -- can be omitted (then, the default covar value 1.0 is used on model loading)
from 
 (select 
     -- train_cw(addBias(features), label) as (feature, weight) -- [hivemall v0.1]
     train_cw(addBias(features), label) as (feature, weight, covar) -- [hivemall v0.2 or later]
  from 
     news20b_train_x3
 ) t 
group by feature;
-- SET hive.exec.compress.output=false;
```

## 2nd iteration
```sql
add file hdfs://dm01:8020/user/hive/warehouse/news20.db/news20b_cw_model1;
set hivevar:modelfile=news20b_cw_model1;

create table news20b_cw_model2 as
select 
 feature,
 cast(voted_avg(weight) as float) as weight
from 
 (select 
     train_cw(
        addBias(features), 
        label,
        "-loadmodel ${modelfile}"
     ) as (feature, weight, covar) 
  from 
     news20b_train_x3
 ) t 
group by feature;
```

# Evaluation
```sql
create or replace view news20b_cw_predict2
as
select
  t.rowid, 
  sum(m.weight * t.value) as total_weight,
  case when sum(m.weight * t.value) > 0.0 then 1 else -1 end as label
from 
  news20b_test_exploded t LEFT OUTER JOIN
  news20b_cw_model2 m ON (t.feature = m.feature)
group by
  t.rowid;

create or replace view news20b_cw_submit2
as
select 
  t.rowid,
  t.label as actual, 
  pd.label as predicted
from 
  news20b_test t JOIN news20b_cw_predict2 pd 
    on (t.rowid = pd.rowid);

select count(1)/4996 from news20b_cw_submit2 
where actual = predicted;
```
> 0.9637710168134508 _predication accuracy got improved!_

# News20 multiclass classification with Confidence Weight

## 1st iteration
```sql
use news20;

drop table news20mc_cw_model1;
-- SET hive.exec.compress.output=true;
create table news20mc_cw_model1 as
select 
 label, 
 cast(feature as int) as feature,
 cast(voted_avg(weight) as float) as weight,
 avg(covar) as covar -- can be omitted (then, the default covar value 1.0 is used on model loading)
from 
 (select 
     train_multiclass_cw(addBias(features),label) as (label,feature,weight,covar)
  from 
     news20mc_train_x3
 ) t 
group by label, feature;
-- SET hive.exec.compress.output=false;
```

## 2nd iteration
```sql
add file hdfs://dm01:8020/user/hive/warehouse/news20.db/news20mc_cw_model1;
set hivevar:modelfile=news20mc_cw_model1;

create table news20mc_cw_model2 as
select 
 label, 
 cast(feature as int) as feature,
 cast(voted_avg(weight) as float) as weight
from 
 (select 
     train_multiclass_cw(
       addBias(features),
       label,
        "-loadmodel ${modelfile}"
     ) as (label,feature,weight,covar)
  from 
     news20mc_train_x3
 ) t 
group by label, feature;
```

# Evaluation
```sql
create or replace view news20mc_cw_predict2
as
select 
  rowid, 
  m.col0 as score, 
  m.col1 as label
from (
select
   rowid, 
   maxrow(score, label) as m
from (
  select
    t.rowid,
    m.label,
    sum(m.weight * t.value) as score
  from 
    news20mc_test_exploded t LEFT OUTER JOIN
    news20mc_cw_model2 m ON (t.feature = m.feature)
  group by
    t.rowid, m.label
) t1
group by rowid
) t2;

create or replace view news20mc_cw_submit2 as
select 
  t.label as actual, 
  pd.label as predicted
from 
  news20mc_test t JOIN news20mc_cw_predict2 pd 
    on (t.rowid = pd.rowid);

select count(1)/3993 from news20mc_cw_submit2 
where actual == predicted;
```

> 0.8512396694214877 _prediction accuracy got improved!_