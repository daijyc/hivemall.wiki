[Cross-validation](http://en.wikipedia.org/wiki/Cross-validation_(statistics)#k-fold_cross-validationk-fold cross validation) is a model validation technique for assessing how a prediction model will generalize to an independent data set. This example shows a way to perform [k-fold cross validation](http://en.wikipedia.org/wiki/Cross-validation_(statistics)#k-fold_cross-validation) to evaluate prediction performance.

*Caution:* Matrix factorization is supported in Hivemall v0.3 or later.

# Train, Predict and Evaluation for 10-folds cross validation.
```pig
register hivemall-0.3-with-dependencies.jar

%default mu 3.58176375
%default factor 10
%default iters 50

define array_avg HiveUDAF('hivemall.tools.array.ArrayAvgUDAF');
define train_mf_sgd HiveUDTF('hivemall.mf.MatrixFactorizationSGDUDTF', '(null, null, null, "-factor ${factor} -mu ${mu} -iter ${iters}")');
define mf_predict HiveUDF('hivemall.mf.MFPredictionUDF');
define mae HiveUDAF('hivemall.evaluation.MeanAbsoluteErrorUDAF');
define rmse HiveUDAF('hivemall.evaluation.RootMeanSquaredErrorUDAF');

rmf sgd_model_10fold

define train(a, gid) RETURNS void {
  b = filter $a by gid != $gid;
  c = foreach b generate flatten(train_mf_sgd(userid, movieid, rating, '-factor ${factor} -mu ${mu} -iter ${iters}')) as (idx:int, u_rank:{(rank:float)}, m_rank:{(rank:float)}, u_bias:float, m_bias:float);
  d = group c by idx;
  e = foreach d generate group as idx, array_avg(c.u_rank) as Pu, array_avg(c.m_rank) as Qi, AVG(c.u_bias) as Bu, AVG(c.m_bias) as Bi;
  store e into 'sgd_model_10fold/$gid';
}

define predict(testing, gid) RETURNS f {
  b = filter $testing by gid == $gid;
  sgd_model = load 'sgd_model_10fold/$gid' as (idx:int, Pu:{(float)}, Qi:{(float)}, Bu:double, Bi:double);

  c = join b by userid LEFT OUTER, sgd_model by idx;
  d = foreach c generate b::userid as userid, b::movieid as movieid, b::rating as actual, sgd_model::Pu as Pu, sgd_model::Bu as Bu;

  e = join d by movieid, sgd_model by idx;
  $f = foreach e generate d::actual as actual, mf_predict(d::Pu, sgd_model::Qi, d::Bu, sgd_model::Bi, ${mu}) as predicted;
}

a = load 'fold10' as (gid:int, userid:int, movieid:int, rating:int);
testing = load 'fold10' as (gid:int, userid:int, movieid:int, rating:int);

train(a, 1);
m1 = predict(testing, 1);

train(a, 2);
m2 = predict(testing, 2);

train(a, 3);
m3 = predict(testing, 3);

train(a, 4);
m4 = predict(testing, 4);

train(a, 5);
m5 = predict(testing, 5);

train(a, 6);
m6 = predict(testing, 6);

train(a, 7);
m7 = predict(testing, 7);

train(a, 8);
m8 = predict(testing, 8);

train(a, 9);
m9 = predict(testing, 9);

train(a, 10);
m10 = predict(testing, 10);

train(a, 11);
m11 = predict(testing, 11);

train(a, 12);
m12 = predict(testing, 12);

train(a, 13);
m13 = predict(testing, 13);

train(a, 14);
m14 = predict(testing, 14);

train(a, 15);
m15 = predict(testing, 15);

train(a, 16);
m16 = predict(testing, 16);

train(a, 17);
m17 = predict(testing, 17);

train(a, 18);
m18 = predict(testing, 18);

train(a, 19);
m19 = predict(testing, 19);

train(a, 20);
m20 = predict(testing, 20);

n = union m1, m2, m3, m4, m5, m6, m7, m8, m9, m10, m11, m12, m13, m14, m15, m16, m17, m18, m19, m20;
o = group n all;
p = foreach o generate mae(n.(predicted, actual)) as mae, rmse(n.(predicted, actual)) as rmse;
dump p;
```

> 0.6694806149110043 (MAE)
> 0.8535139613731403 (RMSE)