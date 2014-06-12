## Feature Scaling (Min-Max Normalization)
http://en.wikipedia.org/wiki/Feature_scaling#Rescaling
```
select min(target), max(target)
from (
select target from e2006tfidf_train 
union all
select target from e2006tfidf_test 
) t;
```

> -7.899578       -0.51940954

```
set hivevar:min_target=-7.899578;
set hivevar:max_target=-0.51940954;

create or replace view e2006tfidf_train_scaled 
as
select 
  rowid,
  rescale(target, ${min_target}, ${max_target}) as target, 
  features
from 
  e2006tfidf_train;
```