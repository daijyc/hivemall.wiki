# create a dual table

Put [dual.txt](https://github.com/myui/hivemall/blob/master/scripts/misc/dual.txt) on ~/tmp and load it into dual table as follows:
```sql
create table dual (
  dummy int
);

load data local inpath './tmp/dual.txt' into table dual;
```

# Dataset generation by a single task
```sql
create table regression_data1
as
select regression_datagen("-n_examples 9999 -n_features 10 -seed 100") as (label,features)
from dual;
```
Find the details of the option in [RegressionDataGeneratorUDTF.java](https://github.com/myui/hivemall/blob/master/src/main/hivemall/dataset/RegressionDataGeneratorUDTF.java#L45).

You can generate a sparse dataset as well as a dense dataset. By the default, a sparse dataset is generated.
```sql
hive> desc regression_data1;
OK
label                   float                   None
features                array<string>           None
```