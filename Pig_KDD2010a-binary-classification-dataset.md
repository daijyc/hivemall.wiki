[http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/binary.html#kdd2010 (algebra)](http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/binary.html#kdd2010 (algebra))

* # of classes: 2
* # of data: 8,407,752 (training) / 510,302 (testing)
* # of features: 20,216,830 in about 2.73 GB (training) / 20,216,830 (testing) 

---
# Putting data into HDFS
[conv_pig.awk](https://raw.githubusercontent.com/daijyc/hivemall/master/scripts/misc/conv_pig.awk)
```sh
awk -f conv_pig.awk kdda > kdd10a_train
awk -f conv_pig.awk kdda.t > kdd10a_test
hadoop fs -put kdd10a_train .
hadoop fs -put kdd10a_test .
```

# Make auxiliary tables
```pig
register hivemall-0.3-with-dependencies.jar

%default xtimes 3
%default shufflebuffersize 1000

define rand_amplify HiveUDTF('hivemall.ftvec.amplify.RandomAmplifierUDTF', '(${xtimes}, ${shufflebuffersize}, null, null, null)');
define addBias HiveUDF('hivemall.ftvec.AddBiasUDF');
define amplify HiveUDTF('hivemall.ftvec.amplify.AmplifierUDTF', '(3,null,null)');

rmf kdd10a_train_x3

a = load 'kdd10a_train' as (rowid:long, label:int, features:{(featurepair:chararray)});
b = foreach a generate RANDOM() as rand, rowid, label, features;
c = order b by rand;
d = foreach c generate rowid, label, features;
e = foreach d generate flatten(rand_amplify(${xtimes}, ${shufflebuffersize}, *)) as (rowid, label, features:{(featurepair:chararray)});
store e into 'kdd10a_train_x3';

rmf kdd10a_test_exploded

a = load 'kdd10a_test' as (rowid:long, label:int, features:{(featurepair:chararray)});
b = foreach a generate rowid, label, addBias(features) as features;
c = foreach b generate rowid, label, flatten(features) as featurepair:chararray;
d = foreach c generate rowid, label, flatten(STRSPLIT(featurepair, ':'));
store d into 'kdd10a_test_exploded';
```