## training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define voted_avg HiveUDAF('hivemall.ensemble.bagging.VotedAvgUDAF');
define argmin_kld HiveUDAF('hivemall.ensemble.ArgminKLDistanceUDAF');

--train_arow
define train HiveUDTF('hivemall.classifier.AROWClassifierUDTF');

rmf kdd10b_model

a = load 'kdd10b_train_x3' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, label)) as (feature, weight, covar);
d = group c by feature;
e = foreach d generate group, argmin_kld(c.(weight, covar));
store e into 'kdd10b_model';
```

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

rmf kdd10b_predict

a = load 'kdd10b_test_exploded' as (rowid:int, label:int, feature:int, value:float);
b = load 'kdd10b_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as sum;
}
g = foreach f generate rowid, sum, CASE WHEN sum > 0.0 then 1 else -1 end as label;
store g into 'kdd10b_predict';
```

## evaluation
```pig
a = load 'kdd10b_test' as (rowid:int, label:int);
b = group a all;
c = foreach b generate COUNT(a) as count;

d = load 'kdd10b_predict' as (rowid:int, total_weight:float, label:int);
e = join a by rowid, d by rowid;
f = filter e by a::label == d::label;
g = group f all;
h = foreach g generate (double)COUNT(f) / c.count;
dump h;
```
> 0.8565808971393678