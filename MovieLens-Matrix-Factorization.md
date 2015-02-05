## Calculate the mean rating in the training dataset
```sql
use movielens;

select avg(rating) from training;
```
> 3.593565

## Set variable for training
```sql
-- mean rating
set hivevar:mu=3.593565;
-- number of factors
set hivevar:factor=10;
-- maximum number of training iterations
set hivevar:iters=50;
```
_Due to [a bug](https://issues.apache.org/jira/browse/HIVE-8396) in Hive, do not issue comments in CLI._