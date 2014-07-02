_logress_iter() is deprecated since hivemall v0.2 or later_

---

There are two possible ways to do iterative training in Hivemall.

One is as shown in [this example](https://github.com/myui/hivemall/wiki/a9a-binary-classification-(logistic-regression-with-iterations)) and the other is using [distributed cache](https://github.com/myui/hivemall/pull/64) as follows.

_Note: this feature is supported since hivemall v0.2 (Hive v0.11) or later._

---

# 1st iteration
```sql
use a9a;

set hivevar:total_steps=32561;

-- It would be better to use compressed table because file is distributed to all workers
SET hive.exec.compress.output=true;
-- SET mapred.output.compression.type=BLOCK;
-- SET mapred.output.compression.codec=org.apache.hadoop.io.compress.SnappyCodec;
-- SET mapred.output.compression.codec=org.apache.hadoop.io.compress.GzipCodec;

create table a9a_model1_snappy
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

SET hive.exec.compress.output=false;
```

```sql
-- Copy a hive table on HDFS to distributed cache
add file hdfs://dm01:8020/user/hive/warehouse/a9a.db/a9a_model1_snappy;
```
> /tmp/590a561d-7687-4a30-8028-5c7d21d920f6_resources/a9a_model1_snappy

`[myui@dm01 lr_model_gzip]$ ls /tmp/590a561d-7687-4a30-8028-5c7d21d920f6_resources/a9a_model1_snappy`
> 000000_0.snappy

These files are distributed to workers before lunching a job.

# 2nd iteration


```sql
create table a9a_model2_distcache
as
select 
 feature,
 cast(avg(weight) as float) as weight
from 
 (select 
     logress_iter(
          distcache_gets('a9a_model1_snappy', extract_feature(addBias(features)), cast(0 as float)), 
          label, 
          "-total_steps ${total_steps} -eta0 0.095"
     )  as (feature,weight)
  from 
     a9atrain
 ) t 
group by feature;
```

See [this PR](https://github.com/myui/hivemall/pull/64) to get the detail of **distributed_gets()**.