CAUTION: Anomaly detection is not yet supported in the release/master branch.

---

## Preparation
```
delete jar /home/myui/tmp/hivemall.jar;
add jar /home/myui/tmp/hivemall.jar;

source /home/myui/tmp/define-all.hive;
```

## stats of the dataset
```
select
  min(norm), max(norm), avg(norm), stddev_pop(norm), max(norm) - min(norm)
from (
select
  rowid, 
  sum(sqrt(value * value)) as norm
from 
  testing_exploded2
group by
  rowid
) t;
```
> 26.595598535123084      
> 48.18707257683535       
> 40.90493640103  
> 3.133881506001421  
> 21.591474041712264

## trainining
```sql
SET mapred.reduce.tasks=4;
SET hivevar:radius_ub=40.90493640103;

drop table pa2_model2;
create table pa2_model2
as
select
  feature, 
  cast(avg(weight) as float) as weight
from (
select
  train_uniclass_pa2(features, "-ub ${radius_ub}") as (feature, weight)
from 
  training2
) t
group by feature;

SET mapred.reduce.tasks=-1;
```

```
select weight from pa2_model2 where feature = "+radius";
```
> 37.167213

## prediction

```sql
set hivevar:radius=37.134506;

drop table pa2_predict2;
create table pa2_predict2 
as
select
  t.rowid, 
  t.label,
  sum(sqrt((t.value - m.weight) * (t.value - m.weight))) as norm
from 
  testing_exploded2 t LEFT OUTER JOIN
  pa2_model2 m ON (t.feature = m.feature)
group by
  t.rowid, t.label;
```

## analysis
```sql
select 
  min(norm),max(norm),stddev_pop(norm),avg(norm) 
from 
  pa2_predict2;
```
> 23.081529382761712      
> 44.511708308065984      
> 3.204913890429925       
> 36.89993612383018

```sql
drop table pa2_anomalies2;
create table pa2_anomalies2
as
select * from pa2_predict2
where norm > ${radius};
```

```sql
select count(1) from pa2_anomalies2;
```
> 203281

```sql
select count(1) from pa2_anomalies2 where label != "normal";
```
> 168091

_Found 168091 of 250436 abnormal sessions (67.12%)_

```sql
select
  label, avg(norm) as norm, count(1) as count
from 
  pa2_anomalies2
group by
  label;
```
> apache2 39.34916878358878       509  
> back    40.28675671050065       1095  
> buffer_overflow 38.309150980032314      7  
> httptunnel      39.77997977208051       1  
> ipsweep 39.457078320004754      3  
> mailbomb        37.19911520871081       2136  
> multihop        37.180082740877324      1  
> named   38.79637827426497       2  
> normal  39.105372126648874      35190  
> rootkit 39.14508851098433       2  
> smurf   39.12684894236527       163992  
> snmpguess       37.727602233156986      1  
> warezmaster     38.00085856087423       331  
> worm    37.337096879657864      2  
> xlock   40.57103839055592       7  
> xsnoop  37.95845974893048       2

```sql
select count(1) 
from 
  pa2_anomalies2 p JOIN
  testing_raw t ON (p.rowid = t.rowid)
where 
  p.label != "normal" and t.logged_in = 1;
```
> 4060

_Found 4060 of 11031 intrusions (36.8%)_