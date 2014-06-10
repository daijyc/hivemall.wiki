http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#E2006-tfidf

Prerequisite
============
* [hivemall.jar](https://github.com/myui/hivemall/tree/master/target/hivemall.jar)
* [conv.awk](https://github.com/myui/hivemall/tree/master/scripts/misc/conv.awk)
* [define-all.hive](https://github.com/myui/hivemall/tree/master/scripts/ddl/define-all.hive)

Data preparation
================

```
cd /mnt/archive/datasets/regression/E2006-tfidf
awk -f conv.awk E2006.train > E2006.train.tsv
awk -f conv.awk  E2006.test > E2006.test.tsv
```

```
create database E2006;
use E2006;

delete jar /home/myui/tmp/hivemall.jar;
add jar /home/myui/tmp/hivemall.jar;

source /home/myui/tmp/define-all.hive;

Create external table e2006tfidf_train (
  rowid int,
  target float,
  features ARRAY<STRING>
) 
ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t' COLLECTION ITEMS TERMINATED BY "," 
STORED AS TEXTFILE LOCATION '/dataset/E2006-tfidf/train';

Create external table e2006tfidf_test (
  rowid int, 
  target float,
  features ARRAY<STRING>
) 
ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t' COLLECTION ITEMS TERMINATED BY "," 
STORED AS TEXTFILE LOCATION '/dataset/E2006-tfidf/test';

hadoop fs -put E2006.train.tsv /dataset/E2006-tfidf/train
hadoop fs -put E2006.test.tsv /dataset/E2006-tfidf/test

create table e2006tfidf_test_exploded as
select 
  rowid,
  target,
  split(feature,":")[0] as feature,
  cast(split(feature,":")[1] as float) as value
from 
  e2006tfidf_test LATERAL VIEW explode(addBias(features)) t AS feature;
```

## Feature Scaling (Min-Max Normalization)
http://en.wikipedia.org/wiki/Feature_scaling#Rescaling
```
select min(target), max(target)
from (
select target from e2006tfidf_train 
union all
select target from e2006tfidf_test 
) t;
```

> -7.899578       -0.51940954

```
set hivevar:min_target=-7.899578;
set hivevar:max_target=-0.51940954;

create or replace view e2006tfidf_train_scaled 
as
select 
  rowid,
  rescale(target, ${min_target}, ${max_target}) as target, 
  features
from 
  e2006tfidf_train;
```

## Amplify training examples (global shuffle)
```
-- set mapred.reduce.tasks=32;
set hivevar:xtimes=3;
create or replace view e2006tfidf_train_x3 as 
select * from (
select amplify(${xtimes}, *) as (rowid, target, features) from e2006tfidf_train
) t
CLUSTER BY CAST(rand(47) * 100 as INT), CAST(rand(49) * 100 as INT), CAST(rand(50) * 100 as INT);
-- set mapred.reduce.tasks=-1;
```