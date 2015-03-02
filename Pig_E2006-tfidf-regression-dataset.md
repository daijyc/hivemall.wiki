http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#E2006-tfidf

Prerequisite
============
* [conv_pig.awk](https://raw.githubusercontent.com/daijyc/hivemall/master/scripts/misc/conv_pig.awk)

Data preparation
================

```
awk -f conv_pig.awk E2006.train > E2006.train.tsv
awk -f conv_pig.awk  E2006.test > E2006.test.tsv
```

```pig
register hivemall-0.3-with-dependencies.jar

define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define amplify HiveUDTF('hivemall.ftvec.amplify.AmplifierUDTF', '(3,null,null)');

rmf e2006tfidf_train_x3

a = load 'E2006.train.tsv' as (rowid:int, target:float, features:{(featurepair:chararray)});
b = foreach a generate flatten(amplify(3, *)) as (rowid:int,target:float,features:{(featurepair:chararray)});
c = foreach b generate RANDOM() as rand, rowid, target, features;
d = order c by rand;
e = foreach d generate rowid, target, features;
store e into 'e2006tfidf_train_x3';

rmf e2006tfidf_test_exploded

a = load 'E2006.test.tsv' as (rowid:int, target:float, features:{(featurepair:chararray)});
b = foreach a generate rowid, target, addBias(features) as features;
c = foreach b generate rowid, target, flatten(features) as featurepair:chararray;
d = foreach c generate rowid, target, flatten(STRSPLIT(featurepair, ':'));
store d into 'e2006tfidf_test_exploded';
```