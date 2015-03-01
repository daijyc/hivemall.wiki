#[Perceptron]

## model building
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--perceptron
define train HiveUDTF('hivemall.classifier.PerceptronUDTF');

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
> 0.9477582065652522

---
#[Passive Aggressive]

## model building
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--train_pa
define train HiveUDTF('hivemall.classifier.PassiveAggressiveUDTF');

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
> 0.9603682946357086

---
#[Passive Aggressive (PA1)]

## model building
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--train_pa1
define train HiveUDTF('hivemall.classifier.PassiveAggressiveUDTF\$PA1');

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
> 0.9601681345076061

---
#[Passive Aggressive (PA2)]

## model building
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');

--train_pa2
define train HiveUDTF('hivemall.classifier.PassiveAggressiveUDTF\$PA2');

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
> 0.9597678142514011