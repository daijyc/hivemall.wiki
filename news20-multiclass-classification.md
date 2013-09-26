Preparation
=========

## UDF preparation
```
delete jar /home/myui/tmp/hivemall.jar;
add jar /home/myui/tmp/hivemall.jar;

drop temporary function train_pa2;
create temporary function train_pa2 as 'hivemall.classifier.multiclass.MulticlassPassiveAggressiveUDTF$PA2';

drop temporary function addBias;
create temporary function addBias as 'hivemall.ftvec.FtvecAddBiasUDF';

drop temporary function maxrow;
create temporary function maxrow as 'hivemall.ensemble.MaxRowUDAF';

drop temporary function voted_avg;
create temporary function voted_avg as 'hivemall.ensemble.bagging.VotedAvgUDAF';
```

---
#[Passive Aggressive (PA2)]

Training
======

## model building
```
create table news20mc_pa2_model1 as
select 
 label, 
 cast(feature as int) as feature,
 cast(voted_avg(weight) as float) as weight
from 
 (select 
     train_pa2(addBias(features),label) as (label,feature,weight)
  from 
     news20mc_train_x3
 ) t 
group by label, feature;
```

## prediction
```
create table news20mc_pa2_predict1 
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
    news20mc_pa2_model1 m ON (t.feature = m.feature)
  group by
    t.rowid, m.label
) t1
group by rowid
) t2;
```

## evaluation
```
create or replace view news20mc_pa2_submit1 as
select 
  t.label as actual, 
  pd.label as predicted
from 
  news20mc_test t JOIN news20mc_pa2_predict1 pd 
    on (t.rowid = pd.rowid);
```

```
select count(1)/3993 from news20mc_pa2_submit1 
where actual == predicted;
```

> 0.7478086651640371 (plain)

> 0.8204357625845229 (x3)

> 0.8204357625845229 (x3 + bagging)

## Cleaning

```
drop table news20mc_pa2_model1;
drop table news20mc_pa2_predict1;
drop view news20mc_pa2_submit1;
```