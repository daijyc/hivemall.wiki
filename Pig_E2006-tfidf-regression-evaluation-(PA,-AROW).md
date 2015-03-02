http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#E2006-tfidf

---
#[PA1a]

##Training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');

--pa1a_regress
define train HiveUDTF('hivemall.regression.PassiveAggressiveRegressionUDTF\$PA1a');

rmf e2006tfidf_model

a = load 'e2006tfidf_train_x3' as (rowid:int, target:float, features:{(featurepair:chararray)});
b = foreach a generate rowid, target, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, target)) as (feature, weight);
d = group c by feature;
e = foreach d generate group, AVG(c.weight);
store e into 'e2006tfidf_model';
```
_Caution: Do not use voted_avg() for regression. voted_avg() is for classification._

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

rmf e2006tfidf_predict

a = load 'e2006tfidf_test_exploded' as (rowid:int, target:float, feature:int, value:float);
b = load 'e2006tfidf_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as predicted;
}
store f into 'e2006tfidf_predict';
```

## evaluation
```pig
define pow HiveUDF('pow');
rmf e2006tfidf_submit

a = load 'E2006.test.tsv' as (rowid:int, target:float);
b = load 'e2006tfidf_predict' as (rowid:int, target:float);
c = join a by rowid, b by rowid;
d = foreach c generate a::target as actual, b::target as predicated;
e = group d all;
f = foreach e generate COUNT(d) as count, AVG(d.actual) as avg_actual, AVG(d.predicated) as avg_predicated;

g = foreach e {
    g0 = foreach d generate pow(predicated - actual, 2.0), pow(actual - f.avg_actual, 2.0), ABS(predicated - actual);
    generate SQRT(SUM(g0.$0)/f.count), SUM(g0.$0)/f.count, SUM(g0.$2)/f.count, 1-SUM(g0.$0)/SUM(g0.$1);
}
dump g;
```
> 0.37383893521086886   0.1397555494795962   0.22852490941443207   0.516566389717989

---
#[PA2a]

##Training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');

--pa2a_regress
define train HiveUDTF('hivemall.regression.PassiveAggressiveRegressionUDTF\$PA2a');

rmf e2006tfidf_model

a = load 'e2006tfidf_train_x3' as (rowid:int, target:float, features:{(featurepair:chararray)});
b = foreach a generate rowid, target, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, target)) as (feature, weight);
d = group c by feature;
e = foreach d generate group, AVG(c.weight);
store e into 'e2006tfidf_model';
```

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

rmf e2006tfidf_predict

a = load 'e2006tfidf_test_exploded' as (rowid:int, target:float, feature:int, value:float);
b = load 'e2006tfidf_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as predicted;
}
store f into 'e2006tfidf_predict';
```

## evaluation
```pig
define pow HiveUDF('pow');
rmf e2006tfidf_submit

a = load 'E2006.test.tsv' as (rowid:int, target:float);
b = load 'e2006tfidf_predict' as (rowid:int, target:float);
c = join a by rowid, b by rowid;
d = foreach c generate a::target as actual, b::target as predicated;
e = group d all;
f = foreach e generate COUNT(d) as count, AVG(d.actual) as avg_actual, AVG(d.predicated) as avg_predicated;

g = foreach e {
    g0 = foreach d generate pow(predicated - actual, 2.0), pow(actual - f.avg_actual, 2.0), ABS(predicated - actual);
    generate SQRT(SUM(g0.$0)/f.count), SUM(g0.$0)/f.count, SUM(g0.$2)/f.count, 1-SUM(g0.$0)/SUM(g0.$1);
}
dump g;
```
> 0.3736707368540301   0.13962981958103382   0.22863297148223655   0.5170013066784156

---
#[AROW]

##Training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');

--arow_regress
define train HiveUDTF('hivemall.regression.AROWRegressionUDTF');

rmf e2006tfidf_pa2a_model

a = load 'e2006tfidf_train_x3' as (rowid:int, target:float, features:{(featurepair:chararray)});
b = foreach a generate rowid, target, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, target)) as (feature, weight, covar);
d = group c by feature;
e = foreach d generate group, AVG(c.weight);
store e into 'e2006tfidf_model';
```

## prediction
```pig
register hivemall-0.3-with-dependencies.jar

rmf e2006tfidf_predict

a = load 'e2006tfidf_test_exploded' as (rowid:int, target:float, feature:int, value:float);
b = load 'e2006tfidf_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as predicted;
}
store f into 'e2006tfidf_predict';
```

## evaluation
```pig
define pow HiveUDF('pow');
rmf e2006tfidf_submit

a = load 'E2006.test.tsv' as (rowid:int, target:float);
b = load 'e2006tfidf_predict' as (rowid:int, target:float);
c = join a by rowid, b by rowid;
d = foreach c generate a::target as actual, b::target as predicated;
e = group d all;
f = foreach e generate COUNT(d) as count, AVG(d.actual) as avg_actual, AVG(d.predicated) as avg_predicated;

g = foreach e {
    g0 = foreach d generate pow(predicated - actual, 2.0), pow(actual - f.avg_actual, 2.0), ABS(predicated - actual);
    generate SQRT(SUM(g0.$0)/f.count), SUM(g0.$0)/f.count, SUM(g0.$2)/f.count, 1-SUM(g0.$0)/SUM(g0.$1);
}
dump g;
```
> 0.3736707368540301   0.13962981958103382   0.22863297148223655   0.5170013066784156

--- 
#[AROWe]
AROWe is a modified version of AROW that uses Hinge loss (epsilion = 0.1)

##Training
```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');

--arowe_regress
define train HiveUDTF('hivemall.regression.AROWRegressionUDTF\$AROWe');

rmf e2006tfidf_pa2a_model

a = load 'e2006tfidf_train_x3' as (rowid:int, target:float, features:{(featurepair:chararray)});
b = foreach a generate rowid, target, addBias(features) as features:{(featurepair:chararray)};
c = foreach b generate flatten(train(features, target)) as (feature, weight, covar);
d = group c by feature;
e = foreach d generate group, AVG(c.weight);
store e into 'e2006tfidf_model';
```

## prediction
```sql
register hivemall-0.3-with-dependencies.jar

rmf e2006tfidf_predict

a = load 'e2006tfidf_test_exploded' as (rowid:int, target:float, feature:int, value:float);
b = load 'e2006tfidf_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight, a::value as value;
e = group d by rowid;
f = foreach e {
    sum = foreach d generate weight * value;
    generate group as rowid, SUM(sum) as predicted;
}
store f into 'e2006tfidf_predict';
```

## evaluation
```pig
define pow HiveUDF('pow');
rmf e2006tfidf_submit

a = load 'E2006.test.tsv' as (rowid:int, target:float);
b = load 'e2006tfidf_predict' as (rowid:int, target:float);
c = join a by rowid, b by rowid;
d = foreach c generate a::target as actual, b::target as predicated;
e = group d all;
f = foreach e generate COUNT(d) as count, AVG(d.actual) as avg_actual, AVG(d.predicated) as avg_predicated;

g = foreach e {
    g0 = foreach d generate pow(predicated - actual, 2.0), pow(actual - f.avg_actual, 2.0), ABS(predicated - actual);
    generate SQRT(SUM(g0.$0)/f.count), SUM(g0.$0)/f.count, SUM(g0.$2)/f.count, 1-SUM(g0.$0)/SUM(g0.$1);
}
dump g;
```
> 0.3736707368540301   0.13962981958103382   0.22863297148223655   0.5170013066784156