[http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/binary.html#kdd2010 (bridge to algebra)](http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/binary.html#kdd2010 (bridge to algebra))

* # of classes: 2
* # of data: 19,264,097 / 748,401 (testing)
* # of features: 29,890,095 / 29,890,095 (testing)

---
# Define training/testing tables
```pig
register hivemall-0.3-with-dependencies.jar

%default xtimes 3
%default shufflebuffersize 1000

define rand_amplify HiveUDTF('hivemall.ftvec.amplify.RandomAmplifierUDTF', '(${xtimes}, ${shufflebuffersize}, null, null, null)');
define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define amplify HiveUDTF('hivemall.ftvec.amplify.AmplifierUDTF', '(3,null,null)');

rmf kdd10b_train_x3

a = load 'kdd10b_train' as (rowid:long, label:int, features:{(featurepair:chararray)});
b = foreach a generate RANDOM() as rand, rowid, label, features;
c = order b by rand;
d = foreach c generate rowid, label, features;
e = foreach d generate flatten(rand_amplify(${xtimes}, ${shufflebuffersize}, *)) as (rowid, label, features:{(featurepair:chararray)});
store e into 'kdd10b_train_x3';

rmf kdd10b_test_exploded

a = load 'kdd10b_test' as (rowid:long, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features;
c = foreach b generate rowid, label, flatten(features) as featurepair:chararray;
d = foreach c generate rowid, label, flatten(STRSPLIT(featurepair, ':'));
store d into 'kdd10b_test_exploded';
```
# Putting data into HDFS
[conv.awk](https://raw.githubusercontent.com/daijyc/hivemall/master/scripts/misc/conv_pig.awk)
```sh
awk -f conv_pig.awk kddb > kdd10b_train
awk -f conv_pig.awk kddb.t > kdd10b_test
hadoop fs -put kdd10b_train .
hadoop fs -put kdd10b_test .
```