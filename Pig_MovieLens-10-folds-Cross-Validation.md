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

define train(gid) RETURNS void {
  a = load 'fold10' as (gid:int, userid:int, movieid:int, rating:int);
  b = filter a by gid != $gid;
  c = foreach b generate flatten(train_mf_sgd(userid, movieid, rating, '-factor ${factor} -mu ${mu} -iter ${iters}')) as (idx:int, u_rank:{(rank:float)}, m_rank:{(rank:float)}, u_bias:float, m_bias:float);
  d = group c by idx;
  e = foreach d generate group as idx, array_avg(c.u_rank) as Pu, array_avg(c.m_rank) as Qi, AVG(c.u_bias) as Bu, AVG(c.m_bias) as Bi;
  store e into 'sgd_model_10fold/$gid';
}

define predict(gid) RETURNS f {
  testing = load 'fold10' as (gid:int, userid:int, movieid:int, rating:int);
  b = filter testing by gid == $gid;
  sgd_model = load 'sgd_model_10fold/$gid' as (idx:int, Pu:{(float)}, Qi:{(float)}, Bu:double, Bi:double);

  c = join b by userid LEFT OUTER, sgd_model by idx;
  d = foreach c generate b::userid as userid, b::movieid as movieid, b::rating as actual, sgd_model::Pu as Pu, sgd_model::Bu as Bu;

  e = join d by movieid, sgd_model by idx;
  $f = foreach e generate d::actual as actual, mf_predict(d::Pu, sgd_model::Qi, d::Bu, sgd_model::Bi, ${mu}) as predicted;
}

train(1);
m1 = predict(1);

train(2);
m2 = predict(2);

train(3);
m3 = predict(3);

train(4);
m4 = predict(4);

train(5);
m5 = predict(5);

train(6);
m6 = predict(6);

train(7);
m7 = predict(7);

train(8);
m8 = predict(8);

train(9);
m9 = predict(9);

train(10);
m10 = predict(10);

train(11);
m11 = predict(11);

train(12);
m12 = predict(12);

train(13);
m13 = predict(13);

train(14);
m14 = predict(14);

train(15);
m15 = predict(15);

train(16);
m16 = predict(16);

train(17);
m17 = predict(17);

train(18);
m18 = predict(18);

train(19);
m19 = predict(19);

train(20);
m20 = predict(20);

n = union m1, m2, m3, m4, m5, m6, m7, m8, m9, m10, m11, m12, m13, m14, m15, m16, m17, m18, m19, m20;
o = group n all;
p = foreach o generate mae(n.(predicted, actual)) as mae, rmse(n.(predicted, actual)) as rmse;
dump p;
```

> 0.6694806149110043 (MAE)
> 0.8535139613731403 (RMSE)