a9a
===
http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/binary.html#a9a

_Training with iterations is OBSOLUTE in Hivemall._  
_Using amplifier and shuffling inputs is RECOMMENDED in Hivemall._

---

## UDF preparation
```
delete jar /home/myui/tmp/hivemall.jar;
add jar /home/myui/tmp/hivemall.jar;

source /home/myui/tmp/define-all.hive;
```
---

```
select count(1) from a9atrain;
-- set total_steps ideally be "count(1) / #map tasks"
set hivevar:total_steps=32561;

select count(1) from a9atest;
set hivevar:num_test_instances=16281;
```

1st training iteration
--------------------------

## training
```
create table a9a_model1 
as
select 
 cast(feature as int) as feature,
 cast(avg(weight) as float) as weight
from 
 (select 
     logress(addBias(features),label,"-total_steps ${total_steps}") as (feature,weight)
  from 
     a9atrain
 ) t 
group by feature;
```
_"-total_steps" option is optional for logress() function._  
_I recommend you NOT to use options (e.g., total_steps and eta0) if you are not familiar with those options. Hivemall then uses an autonomic ETA (learning rate) estimator._

## prediction
```
create or replace view a9a_predict1 
as
select
  t.rowid, 
  sigmoid(sum(m.weight * t.value)) as prob,
  sum(m.weight * t.value) as total_weight,
  CAST((case when sum(m.weight * t.value) > 0.0 then 1.0 else 0.0 end) as FLOAT) as label
from 
  a9atest_exploded t LEFT OUTER JOIN
  a9a_model1 m ON (t.feature = m.feature)
group by
  t.rowid;
```

## evaluation
```
create or replace view a9a_submit1 as
select 
  t.label as actual, 
  pd.label as predicted, 
  pd.prob as probability
from 
  a9atest t JOIN a9a_predict1 pd 
    on (t.rowid = pd.rowid);
```

```
select count(1) / ${num_test_instances} from a9a_submit1 
where actual == predicted;
```
> 0.8430071862907684

---

2nd training iteration
--------------------------

## input data preparation
```
create or replace view a9atrain_iter2
as
select
  t.rowid,
  t.label,
  to_ordered_map(t.feature, m.weight) as featuresWithWeight
from 
  a9atrain_exploded t LEFT OUTER JOIN
  a9a_model1 m ON (t.feature = m.feature)
group by
  t.rowid, t.label;
-- order by rowid;
```

## training
```
create table a9a_model2 
as
select 
 feature,
 cast(avg(weight) as float) as weight
from 
 (select 
     logress_iter(featuresWithWeight,label,"-total_steps ${total_steps} -eta0 0.095") as (feature,weight)
  from 
     a9atrain_iter2
 ) t 
group by feature;
```
_Default eta0 is 0.1._

## prediction
```
create or replace view a9a_predict2
as
select
  t.rowid,
  sigmoid(sum(m.weight * t.value)) as prob,
  sum(m.weight * t.value) as total_weight,
  CAST((case when sum(m.weight * t.value) > 0.0 then 1.0 else 0.0 end) as FLOAT) as label
from 
  a9atest_exploded t LEFT OUTER JOIN
  a9a_model2 m ON (t.feature = m.feature)
group by
  t.rowid;
```

## evaluation
```
create or replace view a9a_submit2 
as
select 
  t.label as actual, 
  pd.label as predicted, 
  pd.prob as probability
from 
  a9atest t JOIN a9a_predict2 pd 
    on (t.rowid = pd.rowid);
```

```
select count(1) / ${num_test_instances} from a9a_submit2
where actual == predicted;
```
> 0.8433142927338616 (accuracy improved by iterative parameter mixing!)