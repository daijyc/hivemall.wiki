A one-vs-the-rest classifier use the binary classifier for each class.

## training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

define train_arow HiveUDTF('hivemall.classifier.AROWClassifierUDTF');

rmf news20mc_model

DEFINE train(a, l) RETURNS d {
  b = filter $a by label == $l;
  c = foreach b generate rowid, target, addBias(features) as features:{(featurepair:chararray)};
  $d = foreach c generate $l as label, flatten(train_arow(features, target)) as (feature, weight, covar);
}

a = load 'news20_onevsrest_train_x3' as (rowid:int, label:int, target:int, features:{(featurepair:chararray)});
m1 = train(a, 1);
m2 = train(a, 2);
m3 = train(a, 3);
m4 = train(a, 4);
m5 = train(a, 5);
m6 = train(a, 6);
m7 = train(a, 7);
m8 = train(a, 8);
m9 = train(a, 9);
m10 = train(a, 10);
m11 = train(a, 11);
m12 = train(a, 12);
m13 = train(a, 13);
m14 = train(a, 14);
m15 = train(a, 15);
m16 = train(a, 16);
m17 = train(a, 17);
m18 = train(a, 18);
m19 = train(a, 19);
m20 = train(a, 20);

n = union m1, m2, m3, m4, m5, m6, m7, m8, m9, m10, m11, m12, m13, m14, m15, m16, m17, m18, m19, m20;
o = group n by (label, feature);
p = foreach o generate flatten(group) as (label, feature), voted_avg(n.weight) as weight;
store p into 'news20mc_model';
```
Note that the above query is optimized to scan news20_onevsrest_train_x3 once!

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

define maxrow HiveUDAF('hivemall.ensemble.MaxRowUDAF');

rmf news20mc_predict

a = load 'news20mc_test_exploded' as (rowid:int, label:int, feature:int, value:float);
b = load 'news20mc_model' as (label:int, feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::label as label, b::weight as weight, a::value as value;
e = group d by (rowid, label);
f = foreach e {
    sum = foreach d generate weight * value;
    generate flatten(group) as (rowid, label), SUM(sum) as score;
}
g = group f by rowid;
h = foreach g generate group as rowid, flatten(maxrow(f.(score, label))) as (score:double, label:int);
store h into 'news20mc_predict';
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

> 0.8534936138241923

| Algorithm | Accuracy |
|:-----------|------------:|
| AROW(multi-class) | 0.8437265214124718 |
| CW |  0.8569997495617331 |
| AROW(one-vs-rest) | 0.8534936138241923 |