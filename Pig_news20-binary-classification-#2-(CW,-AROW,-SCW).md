# Confidece Weighted (CW)

## training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--train_cw
define train HiveUDTF('hivemall.classifier.ConfidenceWeightedUDTF');

rmf news20_model

a = load 'news20_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, label)) as (feature, weight, covar);
d = group c by feature;
e = foreach d generate group, voted_avg(c.weight);
store e into 'news20_model';
```

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

rmf news20_predict

a = load 'news20_test_exploded' as (rowid:int, label:int, feature:int, value:float);
b = load 'news20_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as sum;
}
g = foreach f generate rowid, sum, CASE WHEN sum > 0.0 then 1 else -1 end as label;
store g into 'news20_predict';
```

## evaluation
```pig
a = load 'news20.test.t' as (rowid:int, label:int);
b = group a all;
c = foreach b generate COUNT(a) as count;

d = load 'news20_predict' as (rowid:int, total_weight:float, label:int);
e = join a by rowid, d by rowid;
f = filter e by a::label == d::label;
g = group f all;
h = foreach g generate (double)COUNT(f) / c.count;
dump h;
```
> 0.9535628502802241


---
# Adaptive Regularization of Weight Vectors (AROW)

## training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--train_arow
define train HiveUDTF('hivemall.classifier.AROWClassifierUDTF');

rmf news20_model

a = load 'news20_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, label)) as (feature, weight, covar);
d = group c by feature;
e = foreach d generate group, voted_avg(c.weight);
store e into 'news20_model';
```

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

rmf news20_predict

a = load 'news20_test_exploded' as (rowid:int, label:int, feature:int, value:float);
b = load 'news20_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as sum;
}
g = foreach f generate rowid, sum, CASE WHEN sum > 0.0 then 1 else -1 end as label;
store g into 'news20_predict';
```

## evaluation
```pig
a = load 'news20.test.t' as (rowid:int, label:int);
b = group a all;
c = foreach b generate COUNT(a) as count;

d = load 'news20_predict' as (rowid:int, total_weight:float, label:int);
e = join a by rowid, d by rowid;
f = filter e by a::label == d::label;
g = group f all;
h = foreach g generate (double)COUNT(f) / c.count;
dump h;
```
> 0.9657726180944756

---
# Soft Confidence-Weighted (SCW1)

## training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--train_scw
define train HiveUDTF('hivemall.classifier.SoftConfideceWeightedUDTF\$SCW1');

rmf news20_model

a = load 'news20_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, label)) as (feature, weight, covar);
d = group c by feature;
e = foreach d generate group, voted_avg(c.weight);
store e into 'news20_model';
```

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

rmf news20_predict

a = load 'news20_test_exploded' as (rowid:int, label:int, feature:int, value:float);
b = load 'news20_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as sum;
}
g = foreach f generate rowid, sum, CASE WHEN sum > 0.0 then 1 else -1 end as label;
store g into 'news20_predict';
```

## evaluation
```pig
a = load 'news20.test.t' as (rowid:int, label:int);
b = group a all;
c = foreach b generate COUNT(a) as count;

d = load 'news20_predict' as (rowid:int, total_weight:float, label:int);
e = join a by rowid, d by rowid;
f = filter e by a::label == d::label;
g = group f all;
h = foreach g generate (double)COUNT(f) / c.count;
dump h;
```
> 0.9395516413130505

---
# Soft Confidence-Weighted (SCW2)

## training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--train_scw2
define train HiveUDTF('hivemall.classifier.SoftConfideceWeightedUDTF\$SCW2');

rmf news20_model

a = load 'news20_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, label)) as (feature, weight, covar);
d = group c by feature;
e = foreach d generate group, voted_avg(c.weight);
store e into 'news20_model';
```

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

rmf news20_predict

a = load 'news20_test_exploded' as (rowid:int, label:int, feature:int, value:float);
b = load 'news20_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as sum;
}
g = foreach f generate rowid, sum, CASE WHEN sum > 0.0 then 1 else -1 end as label;
store g into 'news20_predict';
```

## evaluation
```pig
a = load 'news20.test.t' as (rowid:int, label:int);
b = group a all;
c = foreach b generate COUNT(a) as count;

d = load 'news20_predict' as (rowid:int, total_weight:float, label:int);
e = join a by rowid, d by rowid;
f = filter e by a::label == d::label;
g = group f all;
h = foreach g generate (double)COUNT(f) / c.count;
dump h;
```
> 0.9551641313050441

--

| Algorithm | Accuracy |
|:-----------|------------:|
| Perceptron | 0.9477582065652522 |
| SCW2 | 0.9551641313050441 |
| PA2 | 0.933546837469976 |
| PA1 | 0.9315452361889511 |
| PA | 0.9315452361889511 |
| CW | 0.9535628502802241 |
| AROW | 0.9657726180944756 |
| SCW1 | 0.9395516413130505 |

My recommendation is AROW for classification.