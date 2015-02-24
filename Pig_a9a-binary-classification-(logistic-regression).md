a9a
===
http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/binary.html#a9a

_Training with iterations is OBSOLUTE in Hivemall._
_Using amplifier and shuffling inputs is RECOMMENDED in Hivemall._

---

## UDF preparation
```pig
a = load 'a9a.train' as (rowid:int, label:float, features:{(featurepair:chararray)});
b = group a all;
c = foreach b generate COUNT(a);
dump c;
-- set total_steps ideally be "count(a) / #map tasks"
set hivevar:total_steps=32561;
```

## training
```pig
register hivemall-0.3-with-dependencies.jar

%default total_steps 32561

define logress HiveUDTF('hivemall.regression.LogressUDTF', '(null, null, "-total_steps ${total_steps}")');
define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');

rmf a9a_model1

a = load 'a9a.train' as (rowid:int, label:float, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(logress(features, label, '-total_steps ${total_steps}')) as (feature, weight);
d = group c by feature;
e = foreach d generate group, AVG(c.weight);
store e into 'a9a_model1';
```
_"-total_steps" option is optional for logress() function._
_I recommend you NOT to use options (e.g., total_steps and eta0) if you are not familiar with those options. Hivemall then uses an autonomic ETA (learning rate) estimator._

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

define sigmoid HiveUDF('hivemall.tools.math.SigmodUDF');

rmf a9a_predict1

a = load 'a9a.test.exploded' as (rowid:int, label:float, feature:int, value:float);
b = load 'a9a_model1' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, sigmoid(SUM(sum)) as prob;
}
g = foreach f generate rowid, prob, CASE WHEN prob >= 0.5 then 1 else 0 end as label;
store g into 'a9a_predict1';
```

## evaluation
```pig
a = load 'a9a.test' as (rowid:int, label:int);
b = group a all;
c = foreach b generate COUNT(a) as count;

d = load 'a9a_predict1' as (rowid:int, prob:float, label:int);
e = join a by rowid, d by rowid;
f = filter e by a::label == d::label;
g = group f all;
h = foreach g generate (double)COUNT(f) / c.count;
dump h;
```
> 0.8430071862907684
