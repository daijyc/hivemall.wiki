The task is predicting the click through rate (CTR) of advertisement, meaning that we are to predict the probability of each ad being clicked.   
http://www.kddcup2012.org/c/kddcup2012-track2

_Caution: This example just shows a baseline result. Use token tables and amplifier to get better AUC score._

---
Logistic Regression
===============

## Training
```pig
a = load 'kdd2012_train' as (rand:double, rowid:biginteger, label:float, features:{(featurepair:chararray)});
b = group a all;
c = foreach b generate group, COUNT(a);
dump c;
```
> 235582879

235582879 / 56 (mappers) = 4206837

```pig
register hivemall-0.3-with-dependencies.jar

%default total_steps 5000000

--logress
define train HiveUDTF('hivemall.regression.LogressUDTF', '(null, null, "-total_steps ${total_steps}")');

rmf kdd2012_model

a = load 'kdd2012_train' as (rowid:biginteger, label:float, features:{(featurepair:chararray)});
b = foreach a generate flatten(train(features, label, '-total_steps ${total_steps}')) as (feature, weight);
c = group b by feature;
d = foreach c generate group, AVG(b.weight);
store d into 'kdd2012_model';
```

## Prediction
```pig
register hivemall-0.3-with-dependencies.jar

define sigmoid HiveUDF('hivemall.tools.math.SigmodUDF');

rmf kdd2012_predict

a = load 'kdd2012_test_exploded' as (rowid:int, feature:int);
b = load 'kdd2012_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight;
e = group d by rowid;
f = foreach e generate group as rowid, sigmoid(SUM(d.weight)) as prob;
g = order f by rowid;
store g into 'kdd2012_predict';
```
## Evaluation

[scoreKDD.py](https://github.com/myui/hivemall/blob/master/resources/examples/kddtrack2/scoreKDD.py)

```sh
hadoop fs -getmerge kdd2012_predict kdd2012_predict

gawk -F "\t" '{print $2;}' kdd2012_predict > lr_predict.submit

pypy scoreKDD.py KDD_Track2_solution.csv  lr_predict.submit
```
_Note: You can use python instead of pypy._

| Measure | Score |
|:-----------|------------:|
| AUC  | 0.723726 |
| NWMAE | 0.045819 |
| WRMSE | 0.142883 |
---
Passive Aggressive
===============

## Training
```pig
register hivemall-0.3-with-dependencies.jar

%default total_steps 5000000

--pa1a_regress
define train HiveUDTF('hivemall.regression.PassiveAggressiveRegressionUDTF\$PA1a');

rmf kdd2012_model

a = load 'kdd2012_train' as (rand:double, rowid:biginteger, label:float, features:{(featurepair:chararray)});
b = foreach a generate flatten(train(features, label)) as (feature, weight);
c = group b by feature;
d = foreach c generate group, AVG(b.weight);
store d into 'kdd2012_model';
```
_PA1a is recommended when using PA for regression._

## Prediction
```pig
register hivemall-0.3-with-dependencies.jar

define sigmoid HiveUDF('hivemall.tools.math.SigmodUDF');

rmf kdd2012_predict

a = load 'kdd2012_test_exploded' as (rowid:int, feature:int);
b = load 'kdd2012_model' as (feature:int, weight:float);
c = join a by feature LEFT OUTER, b by feature;
d = foreach c generate a::rowid as rowid, b::weight as weight;
e = group d by rowid;
f = foreach e generate group as rowid, sigmoid(SUM(d.weight)) as prob;
g = order f by rowid;
store g into 'kdd2012_predict';
```
_The "prob" of PA can be used only for ranking and can have a negative value. A higher weight means much likely to be clicked. Note that AUC is sort a measure for evaluating ranking accuracy._

## Evaluation

```sh
hadoop fs -getmerge kdd2012_predict kdd2012_predict

gawk -F "\t" '{print $2;}' kdd2012_predict > lr_predict.submit

pypy scoreKDD.py KDD_Track2_solution.csv  lr_predict.submit
```

| Measure | Score |
|:-----------|------------:|
| AUC  | 0.753533 |
| NWMAE | 0.497703 |
| WRMSE | 0.500100 |