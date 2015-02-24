# kNN search using minhashing
```
register hivemall-0.3-with-dependencies.jar

%default noWeight false
%default topn 10

define minhash HiveUDTF('hivemall.knn.lsh.MinHashUDTF');
define minhashes HiveUDF('hivemall.knn.lsh.MinHashesUDF');
define cosine_sim HiveUDF('hivemall.knn.distance.CosineSimilarityUDF');

rmf news20mc_cluster
rmf news20mc_with_clusterid
rmf extract_target_cluster;

a = load 'news20_scale.train' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = foreach a generate flatten(minhash(rowid, features)) as (clusterId, rowid);
store b into 'news20mc_cluster';

c = join a by rowid, b by rowid;
d = foreach c generate b::clusterId as clusterId, a::rowid as rowid, a::label as label, a::features as features;
store d into 'news20mc_with_clusterid';

e = load 'news20_scale.test' as (rowid:int, label:int, features:{(featurepair:chararray)});
f = filter e by rowid == 1;
g = foreach f generate features, flatten(minhashes(features, ${noWeight})) as clusterId;
store g into 'extract_target_cluster';

h = join d by clusterId, g by clusterId;
i = foreach h generate d::rowid, cosine_sim(d::features, g::features, false) as similarity;
j = order i by similarity desc;
k = limit j ${topn};
dump k;
```

> 

|rowid  | similarity |
|:------|-----------:|
| 2182  | 0.21697778  |
| 5622  | 0.21483186  |
| 962   |  0.13240485 |
| 12242 |  0.12158953 |
| 5102  | 0.11168713  |
| 8562  | 0.107470974 |
| 14396 |0.09949879   |
| 2542  | 0.09011547  |
| 1645  | 0.08894014  |
| 2862  | 0.08800333  |

# Brute force kNN search (based on cosine similarity)
```pig
register hivemall-0.3-with-dependencies.jar

%default topn 10
define cosine_sim HiveUDF('hivemall.knn.distance.CosineSimilarityUDF');

a = load 'news20_scale.train' as (rowid:int, label:int, features:{(featurepair:chararray)});
b = load 'news20_scale.test' as (rowid:int, label:int, features:{(featurepair:chararray)});
c = filter b by rowid == 1;
d = cross a, c;
e = foreach d generate a::rowid, cosine_sim(a::features, c::features, false) as similarity;
f = order e by similarity desc;
g = limit f ${topn};
dump g;
```

> 

|rowid  | similarity |
|:------|-----------:|
| 12902 | 0.47759432 |
| 7922  | 0.4184913  |
| 2382  | 0.21919869 |
| 2182  | 0.21697778 |
| 5622  | 0.21483186 |
| 9562  | 0.21223815 |
| 3222  | 0.164399   |
| 11202 | 0.16439897 |
| 10122 | 0.1620197  |
| 8482  | 0.15229382 |