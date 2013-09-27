http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#E2006-tfidf

Prerequisite
============
* [hivemall.jar](https://github.com/myui/hivemall/tree/master/target/hivemall.jar)
* [conv.awk](https://github.com/myui/hivemall/tree/master/scripts/misc/conv.awk)
* [define-all.hive](https://github.com/myui/hivemall/tree/master/scripts/ddl/define-all.hive)

---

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
```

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
create or replace view e2006tfidf_train_scaled 
as
select 
  rowid,
  (target - (-0.51940954)) / ((-7.899578) - (-0.51940954)) as target,
  features
from 
  e2006tfidf_train;
```

```
create or replace e2006tfidf_train_x3_vw
as
select * from (
select
  *
from
  e2006tfidf_train
union all
select
  *
from
  e2006tfidf_train
union all
select
  *
from
  e2006tfidf_train
) t
CLUSTER BY CAST(rand(47) * 100 as INT), CAST(rand(49) * 100 as INT), CAST(rand(50) * 100 as INT);

drop temporary function amplify;
create temporary function amplify as 'hivemall.tools.AmplifierUDTF';

set mapred.reduce.tasks=32;
set hivevar:xtimes=3;
create or replace view e2006tfidf_train_x3 as 
select * from (
select amplify(${xtimes}, *) as (rowid, target, features) from e2006tfidf_train
) t
CLUSTER BY CAST(rand(47) * 100 as INT), CAST(rand(49) * 100 as INT), CAST(rand(50) * 100 as INT);
set mapred.reduce.tasks=-1;

drop temporary function concat_array;
create temporary function concat_array as 'hivemall.tools.array.ConcatArrayUDF';

create table e2006tfidf_test_exploded as
select 
  rowid,
  target,
  split(feature,":")[0] as feature,
  cast(split(feature,":")[1] as float) as value
from 
  e2006tfidf_test LATERAL VIEW explode(concat_array(features,array("bias:1"))) t AS feature;
```