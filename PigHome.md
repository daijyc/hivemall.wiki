This is the wiki for how to use Hivemall with Pig.

## Dataset generation

1. [classification/logistic regression](https://github.com/daijyc/hivemall/wiki/Pig_Logistic-regression-dataset-generation)

# Binary Classification

### a9a binary classification
* [Data preparation](https://github.com/daijyc/hivemall/wiki/Pig_a9a-binary-dataset)

1. [Logistic Regression](https://github.com/daijyc/hivemall/wiki/Pig_a9a-binary-classification-(logistic-regression))
2. [Iterative training using distributed cache](https://github.com/daijyc/hivemall/wiki/Pig_Iterative-training-using-distributed-cache)

### news20 binary classification
* [Data preparation](https://github.com/daijyc/hivemall/wiki/Pig_news20-binary-dataset)

1. [Perceptron, Passive Aggressive](https://github.com/daijyc/hivemall/wiki/Pig_news20-binary-classification-%231-(Perceptron-PA))
2. [CW, AROW, SCW](https://github.com/daijyc/hivemall/wiki/Pig_news20-binary-classification-%232-(CW,-AROW,-SCW))
3. [AdaGradRDA, AdaGrad, AdaDelta](https://github.com/daijyc/hivemall/wiki/Pig_news20-binary-classification-AdaGradRDA-AdaGrad-AdaDelta)

### KDD2010a/b binary classification
* [Data preparation for KDD10a](https://github.com/daijyc/hivemall/wiki/Pig_KDD2010a-binary-classification-dataset)

1. [PA/CW/AROW/SCW](https://github.com/daijyc/hivemall/wiki/Pig_KDD2010a-classification)

* [Data preparation for KDD10b](https://github.com/daijyc/hivemall/wiki/Pig_KDD2010b-binary-classification-dataset)

1. [AROW](https://github.com/daijyc/hivemall/wiki/Pig_KDD2010b-arow-classification)

### Webspam binary classification
* [Data pareparation](https://github.com/daijyc/hivemall/wiki/Pig_webspam-dataset)

1. [PA1,AROW,SCW](https://github.com/daijyc/hivemall/wiki/Pig_webspam-binary-classification)

# Multiclass Classification

### news20 multiclass classification
* [Data preparation](https://github.com/daijyc/hivemall/wiki/Pig_news20-multiclass-dataset)
* [Data preparation for one vs the rest classifiers](https://github.com/daijyc/hivemall/wiki/Pig_news20-multiclass-dataset-(preparation-for-one-vs-the-rest-classifiers))

1. [PA](https://github.com/daijyc/hivemall/wiki/Pig_news20-multiclass-classification-%231-(PA))
2. [CW, AROW, SCW](https://github.com/daijyc/hivemall/wiki/Pig_news20-multiclass-classification-%232-(CW,-AROW,-SCW))
3. [Ensemble learning](https://github.com/daijyc/hivemall/wiki/Pig_news20-multiclass-classification-%233-Ensemble-learning)
4. [one vs the rest classifier](https://github.com/daijyc/hivemall/wiki/Pig_news20-multiclass-classification-%234-one-vs-the-rest-classifier)

# Regression

### E2006 tfidf regression
* [Data preparation](https://github.com/daijyc/hivemall/wiki/Pig_E2006-tfidf-regression-dataset)

1. [Passive Aggressive, AROW](https://github.com/daijyc/hivemall/wiki/Pig_E2006-tfidf-regression-evaluation-(PA,-AROW))

### KDDCup 2012 track 2 CTR prediction
* [Data preparation](https://github.com/daijyc/hivemall/wiki/Pig_KDDCup-2012-track-2-CTR-prediction-dataset)

1. [Logistic Regression, Passive Aggressive](https://github.com/daijyc/hivemall/wiki/Pig_KDDCup-2012-track-2-CTR-prediction-(regression))
2. [Logistic Regression with Amplifier](https://github.com/daijyc/hivemall/wiki/Pig_Tips-%231-use-rand_amplify()-instead-of-iterations)
3. [AdaGrad, AdaDelta](https://github.com/daijyc/hivemall/wiki/Pig_KDDCup-2012-track-2-CTR-prediction-AdaGrad-AdaDelta)

# Recommendation

### News20 multiclass related article recommendation
* [Data preparation](https://github.com/daijyc/hivemall/wiki/Pig_news20-multiclass-dataset)

1. [LSH/Minhash](https://github.com/daijyc/hivemall/wiki/Pig_Recommendation-using-Min-wise-LSH-(minhash))

### MovieLens movie recommendation
* [Data preparation](https://github.com/daijyc/hivemall/wiki/Pig_MovieLens-Dataset)

1. [Matrix Factorization](https://github.com/daijyc/hivemall/wiki/Pig_MovieLens-Matrix-Factorization)
2. [10-fold Cross Validation (Matrix Factorization)](https://github.com/daijyc/hivemall/wiki/Pig_MovieLens-10-folds-Cross-Validation)

# Nearest Neighbor

### News20 multiclass similar article search
* [Data preparation](https://github.com/daijyc/hivemall/wiki/Pig_news20-multiclass-dataset)

1. [LSH/Minhash and Brute-Force Search](https://github.com/daijyc/hivemall/wiki/Pig_news20-Nearest-Neighbor-(kNN)-Search)
2. [kNN search using b-Bits Minhash](https://github.com/daijyc/hivemall/wiki/Pig_news20-k-NN-search-using-b-Bits-minhash)