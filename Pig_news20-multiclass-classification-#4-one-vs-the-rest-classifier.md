A one-vs-the-rest classifier use the binary classifier for each class.

## training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

define train_arow HiveUDTF('hivemall.classifier.AROWClassifierUDTF');

rmf news20mc_model

DEFINE train(l) RETURNS d {
  a = load 'news20_onevsrest_train_x3' as (rowid:int, label:int, target:int, features:{(featurepair:chararray)});
  b = filter a by label == $l;
  c = foreach b generate rowid, target, addBias(features) as features:{(featurepair:chararray)};
  $d = foreach c generate $l as label, flatten(train_arow(features, target)) as (feature, weight, covar);
}

m1 = train(1);
m2 = train(2);
m3 = train(3);
m4 = train(4);
m5 = train(5);
m6 = train(6);
m7 = train(7);
m8 = train(8);
m9 = train(9);
m10 = train(10);
m11 = train(11);
m12 = train(12);
m13 = train(13);
m14 = train(14);
m15 = train(15);
m16 = train(16);
m17 = train(17);
m18 = train(18);
m19 = train(19);
m20 = train(20);

n = union m1, m2, m3, m4, m5, m6, m7, m8, m9, m10, m11, m12, m13, m14, m15, m16, m17, m18, m19, m20;
o = group n by (label, feature);
p = foreach o generate flatten(group) as (label, feature), voted_avg(n.weight) as weight;
store p into 'news20mc_model';
```
Note that the above query is optimized to scan news20_onevsrest_train_x3 once!

## prediction
```pig
create or replace view news20_onevsrest_arow_predict 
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
    news20_onevsrest_arow_model m ON (t.feature = m.feature)
  group by
    t.rowid, m.label
) t1
group by rowid
) t2;
```

## evaluation
```pig
a = load 'news20_scale.test' as (rowid:int, label:int);
b = group a all;
c = foreach b generate COUNT(a) as count;

d = load 'news20mc_predict' as (rowid:int, score:float, label:int);
e = join a by rowid, d by rowid;
f = filter e by a::label == d::label;
g = group f all;
h = foreach g generate (double)COUNT(f) / c.count;
dump h;
```

> 0.8567493112947658

| Algorithm | Accuracy |
|:-----------|------------:|
| AROW(multi-class) | 0.8474830954169797 |
| CW |  0.850488354620586 |
| AROW(one-vs-rest) | 0.8567493112947658 |