The task is predicting the click through rate (CTR) of advertisement, meaning that we are to predict the probability of each ad being clicked. 
http://www.kddcup2012.org/c/kddcup2012-track2

---

**Dataset**  

|    File    |    Size     |    Records   |
|:-----------|------------:|:------------:|
| KDD_Track2_solution.csv | 244MB | 20,297,595 (20,297,594 w/o header) |
| descriptionid_tokensid.txt | 268MB | 3,171,830 |
| purchasedkeywordid_tokensid.txt | 26MB | 1,249,785 |
| queryid_tokensid.txt | 704MB | 26,243,606 |
| test.txt | 1.3GB | 20,297,594 |
| titleid_tokensid.txt | 171MB | 4,051,441 |
| training.txt | 9.9GB | 149,639,105 |
| serid_profile.txt | 283MB | 23,669,283 |

![tables](https://raw.github.com/myui/hivemall/master/resources/examples/kddtrack2/tables.png)

_Tokens are actually not used in this example. Try using them on your own._

---

```sh
gawk '{print NR"\t"$0;}' training.txt > training2.txt
hadoop fs -put training2.txt training.txt

gawk '{print NR"\t"$0;}' test.txt > test2.txt
hadoop fs -put test2.txt test.txt
```

## Converting feature representation by feature hashing
http://en.wikipedia.org/wiki/Feature_hashing

*mhash* is the MurmurHash3 function to convert a feature vector into a hash value.

```pig
rmf kdd2012_train

a = load 'training.txt' as (rowid:biginteger, clicks:int, impression:int, displayurl:chararray, adid:int, advertiserid:int, depth:int, position:int, queryid:int, keywordid:int,
    titleid:int, descriptionid:int, userid:int);
b = load 'userid_profile.txt' as (userid:int, gender:int, age:int);
c = join a by userid left outer, b by userid;
d = foreach c generate a::rowid as rowid, clicks as clicks, impression - clicks as noclick,
    mhash(concat('1:', displayurl)) as displayurl,
    mhash(concat('2:', adid)) as adid,
    mhash(concat('3:', advertiserid)) as advertiserid,
    mhash(concat('4:', depth)) as depth,
    mhash(concat('5:', position)) as position,
    mhash(concat('6:', queryid)) as queryid,
    mhash(concat('7:', keywordid)) as keywordid,
    mhash(concat('8:', titleid)) as titleid,
    mhash(concat('9:', descriptionid)) as descriptionid,
    mhash(concat('10:', a::userid)) as userid,
    mhash(concat('11:', COALESCE(gender,'0'))) as gender,
    mhash(concat('12:', COALESCE(age,'-1'))) as age,
    -1 as bias;

e = stream d through CMD as (rowid:biginteger, label:float, features:{(featurepair:chararray)});
f = foreach e generate RANDOM() as rand, rowid, label, features;
g = order f by rand;
h = foreach g generate rowid, label, features;
store h into 'kdd2012_train';

rmf kdd2012_test
rmf kdd2012_test_exploded

a = load 'test.txt' as (rowid:biginteger, displayurl:chararray, adid:int, advertiserid:int, depth:int, position:int, queryid:int, keywordid:int,
    titleid:int, descriptionid:int, userid:int);
b = load 'userid_profile.txt' as (userid:int, gender:int, age:int);
c = join a by userid left outer, b by userid;
d = foreach c generate a::rowid as rowid,
    mhash(concat('1:', displayurl)) as displayurl,
    mhash(concat('2:', adid)) as adid,
    mhash(concat('3:', advertiserid)) as advertiserid,
    mhash(concat('4:', depth)) as depth,
    mhash(concat('5:', position)) as position,
    mhash(concat('6:', queryid)) as queryid,
    mhash(concat('7:', keywordid)) as keywordid,
    mhash(concat('8:', titleid)) as titleid,
    mhash(concat('9:', descriptionid)) as descriptionid,
    mhash(concat('10:', a::userid)) as userid,
    mhash(concat('11:', COALESCE(gender,'0'))) as gender,
    mhash(concat('12:', COALESCE(age,'-1'))) as age,
    -1 as bias;
e = foreach d generate rowid, array(displayurl, adid, advertiserid, depth, position, queryid, keywordid, titleid, descriptionid, userid, gender, age, bias) as features;

store e into 'kdd2012_test';

f = foreach e generate rowid, flatten(features);
store f into 'kdd2012_test_exploded';

```
_Caution: We recommend you to set "mapred.reduce.tasks" in the above example to partition the training_orcfile table into pieces._