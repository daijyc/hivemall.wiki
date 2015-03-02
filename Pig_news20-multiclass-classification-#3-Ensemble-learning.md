This example explains how to run ensemble learning in Hivemall.   
Two heads are better than one? Let's verify it by ensemble learning.

---

## training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

define train_multiclass_cw HiveUDTF('hivemall.classifier.multiclass.MulticlassConfidenceWeightedUDTF');
define train_multiclass_arow HiveUDTF('hivemall.classifier.multiclass.MulticlassAROWClassifierUDTF');
define train_multiclass_scw HiveUDTF('hivemall.classifier.multiclass.MulticlassSoftConfidenceWeightedUDTF\$SCW1');

rmf news20mc_model

a1 = load 'news20mc_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b1 = foreach a1 generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c1 = foreach b1 generate flatten(train_multiclass_cw(features, label)) as (label, feature, weight, covar);

a2 = load 'news20mc_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b2 = foreach a2 generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c2 = foreach b2 generate flatten(train_multiclass_arow(features, label)) as (label, feature, weight, covar);

a3 = load 'news20mc_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b3 = foreach a3 generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c3 = foreach b3 generate flatten(train_multiclass_scw(features, label)) as (label, feature, weight, covar);

d = union c1, c2, c3;

e = group d by (label, feature);
f = foreach e generate flatten(group) as (label, feature), voted_avg(d.weight);
store f into 'news20mc_model';
```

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

> 0.8537440520911596

---

Unfortunately, too many cooks spoil the broth in this case :-(

| Algorithm | Accuracy |
|:-----------|------------:|
| AROW | 0.8437265214124718 |
| SCW2 |  0.8549962434259955 |
| Ensemble(model) | 0.8537440520911596 |
| CW |  0.8569997495617331 |


---

[Case2] Prediction ensemble
=================

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');
define maxrow HiveUDAF('hivemall.ensemble.MaxRowUDAF');

define train_multiclass_cw HiveUDTF('hivemall.classifier.multiclass.MulticlassConfidenceWeightedUDTF');
define train_multiclass_arow HiveUDTF('hivemall.classifier.multiclass.MulticlassAROWClassifierUDTF');
define train_multiclass_scw HiveUDTF('hivemall.classifier.multiclass.MulticlassSoftConfidenceWeightedUDTF\$SCW1');


DEFINE train(algo) RETURNS void {
  a = load 'news20mc_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
  b = foreach a generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
  c = foreach b generate flatten($algo(features, label)) as (label, feature, weight, covar);
  d = group c by (label, feature);
  e = foreach d generate flatten(group) as (label, feature), voted_avg(c.weight);
  store e into 'news20mc_model';
}

DEFINE predict() RETURNS h {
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
  $h = foreach g generate group as rowid, flatten(maxrow(f.(score, label))) as (score:double, label:int);
}

rmf news20mc_model
train(train_multiclass_cw);
m1 = predict();

rmf news20mc_model
train(train_multiclass_arow);
m2 = predict();

rmf news20mc_model
train(train_multiclass_scw);
m3 = predict();

rmf news20mc_predict
n = union m1, m2, m3;
o = group n by rowid;
p = foreach o generate group as rowid, flatten(maxrow(n.(score, label))) as (score:double, label:int);
store p into 'news20mc_predict';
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

> 0.8467317806160781

Unfortunately, too many cooks spoil the broth in this case too :-(

| Algorithm | Accuracy |
|:-----------|------------:|
| AROW | 0.8437265214124718 |
| SCW2 |  0.8549962434259955 |
| Ensemble(model) | 0.8537440520911596 |
| Ensemble(prediction) | 0.8467317806160781 |
| CW |  0.8569997495617331 |