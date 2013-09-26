http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#E2006-tfidf

---

#[Preparation]

```
delete jar /home/myui/tmp/hivemall.jar;
add jar /home/myui/tmp/hivemall.jar;

drop temporary function concat_array;
create temporary function concat_array as 'hivemall.tools.array.ConcatArrayUDF';

drop temporary function logress;
create temporary function logress as 'hivemall.regression.LogressUDTF';

drop temporary function logress_iter;
create temporary function logress_iter as 'hivemall.regression.LogressIterUDTF';

drop temporary function pa1_regress;
create temporary function pa1_regress as 'hivemall.regression.PassiveAggressiveRegressionUDTF';

drop temporary function pa1a_regress;
create temporary function pa1a_regress as 'hivemall.regression.PassiveAggressiveRegressionUDTF$PA1a';

drop temporary function pa2_regress;
create temporary function pa2_regress as 'hivemall.regression.PassiveAggressiveRegressionUDTF$PA2';

drop temporary function pa2a_regress;
create temporary function pa2a_regress as 'hivemall.regression.PassiveAggressiveRegressionUDTF$PA2a';
```

---
#[PA1a]

##Training
```
set mapred.reduce.tasks=64;
create table e2006tfidf_pa1a_model as
select 
 feature,
 cast(avg(weight) as float) as weight
from 
 (select 
     pa1a_regress(concat_array(features,array("bias:1")),target) as (feature,weight)
  from 
     e2006tfidf_train_x3
 ) t 
group by feature;
set mapred.reduce.tasks=-1;
```

## prediction
```
create or replace view e2006tfidf_pa1a_predict
as
select
  t.rowid, 
  sum(m.weight * t.value) as predicted
from 
  e2006tfidf_test_exploded t LEFT OUTER JOIN
  e2006tfidf_pa1a_model m ON (t.feature = m.feature)
group by
  t.rowid;
```

## evaluation
```
create or replace view  e2006tfidf_pa1a_submit as
select 
  t.target as actual, 
  pd.predicted as predicted
from 
  e2006tfidf_test  t JOIN e2006tfidf_pa1a_predict pd 
    on (t.rowid = pd.rowid);

select avg(actual), avg(predicted) from e2006tfidf_pa1a_submit;
> -3.8200363760415414     -3.894929077089026

set hivevar:mean_actual=-3.8200363760415414;

select 
   sqrt(sum(pow(predicted - actual,2.0))/count(1)) as RMSE, 
   sum(pow(predicted - actual,2.0))/count(1) as MSE, 
   sum(pow(ln(predicted) - ln(actual),2.0))/count(1) as lnMSE, 
   sum(abs(predicted - actual))/count(1) as MAE,
   1 - sum(pow(actual - predicted,2.0)) / sum(pow(actual - ${mean_actual},2.0)) as R2
from 
   e2006tfidf_pa1a_submit;
```
> 0.38127843685010177     0.14537324640685706     NULL    0.24061644692412207    0.4971340056936787

---
#[PA2a]

##Training
```
set mapred.reduce.tasks=64;
create table e2006tfidf_pa2a_model as
select 
 feature,
 cast(avg(weight) as float) as weight
from 
 (select 
     pa2a_regress(concat_array(features,array("bias:1")),target) as (feature,weight)
  from 
     e2006tfidf_train_x3
 ) t 
group by feature;
set mapred.reduce.tasks=-1;
```

## prediction
```
create or replace view e2006tfidf_pa2a_predict
as
select
  t.rowid, 
  sum(m.weight * t.value) as predicted
from 
  e2006tfidf_test_exploded t LEFT OUTER JOIN
  e2006tfidf_pa2a_model m ON (t.feature = m.feature)
group by
  t.rowid;
```

## evaluation
```
create or replace view e2006tfidf_pa2a_submit as
select 
  t.target as actual, 
  pd.predicted as predicted
from 
  e2006tfidf_test  t JOIN e2006tfidf_pa2a_predict pd 
    on (t.rowid = pd.rowid);

select avg(actual), avg(predicted) from e2006tfidf_pa2a_submit;
> -3.8200363760415414     -3.8893592667900907

set hivevar:mean_actual=-3.8200363760415414;

select 
   sqrt(sum(pow(predicted - actual,2.0))/count(1)) as RMSE, 
   sum(pow(predicted - actual,2.0))/count(1) as MSE, 
   sum(pow(ln(predicted) - ln(actual),2.0))/count(1) as lnMSE, 
   sum(abs(predicted - actual))/count(1) as MAE,
   1 - sum(pow(actual - predicted,2.0)) / sum(pow(actual - ${mean_actual},2.0)) as R2
from 
   e2006tfidf_pa2a_submit;
```
> 0.38014114694950535     0.1445072916040854      NULL    0.2389345163408541     0.5001294621045604