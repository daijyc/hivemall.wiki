_Note that this feature is supported since Hivemall v0.3-beta2 or later._

#[AdaGradRDA]

_Note that the current AdaGradRDA implmenetation can only be applied to classification, not to regression, because it uses hinge loss for the loss function._


## model building
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--train_adagrad_rda
define train HiveUDTF('hivemall.classifier.AdaGradRDAUDTF');

rmf news20_model

a = load 'news20_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, label)) as (feature, weight);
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
> SCW1 0.9661729383506805 

> ADAGRAD+RDA 0.9677742193755005

#[AdaGrad]

_Note that AdaGrad is better suited for a regression problem because the current implementation only support logistic loss._

## model building
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');
define convert_label HiveUDF('hivemall.tools.ConvertLabelUDF');

--adagrad
define train HiveUDTF('hivemall.regression.AdaGradUDTF');

rmf news20_model

a = load 'news20_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, convert_label(label) as converted, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, converted)) as (feature, weight);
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
> 0.9549639711769415 (adagrad)

#[AdaDelta]

_Note that AdaDelta is better suited for regression problem because the current implementation only support logistic loss._

## model building
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');
define convert_label HiveUDF('hivemall.tools.ConvertLabelUDF');

--adadelta
define train HiveUDTF('hivemall.regression.AdaDeltaUDTF');

rmf news20_model

a = load 'news20_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, convert_label(label) as converted, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, converted)) as (feature, weight);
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
> 0.9549639711769415 (adagrad)

> 0.9545636509207366 (adadelta)

_Note that AdaDelta often performs better than AdaGrad._