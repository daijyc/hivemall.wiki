Welcome to the hivemall wiki!

![logo](https://raw.github.com/myui/hivemall/master/resources/hivemall-logo_s.png "Hivemall's cute(!?) logo")
# General tips

* [Installation](https://github.com/myui/hivemall/wiki/Installation)
* [Install Hivemall UDFs as permanent functions](https://github.com/myui/hivemall/wiki/Create-Hivemall-UDFs-as-permanent-functions)
* [Adding rowid for each row](https://github.com/myui/hivemall/wiki/Adding-rowid-for-each-row)
* [Hadoop tuning for Hivemall](https://github.com/myui/hivemall/wiki/Hadoop-tuning-for-Hivemall)
* [Compressing a large training table](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-dataset#compressing-large-training-tables)
* [Run Hivemall on Amazon Elastic MapReduce](https://github.com/myui/hivemall/wiki/news20-binary-classification-on-Amazon-Elastic-MapReduce)
* [Run Hivemall with Pig](https://github.com/daijyc/hivemall/wiki/PigHome)

## Troubleshooting
* [OutOfMemoryError in training](https://github.com/myui/hivemall/wiki/OutOfMemoryError-in-training)
* [SemanticException Generate Map Join Task Error: Cannot serialize object](https://github.com/myui/hivemall/wiki/SemanticException-Generate-Map-Join-Task-Error:-Cannot-serialize-object)
* [Asterisk argument for UDTF does not work](https://github.com/myui/hivemall/wiki/Asterisk-argument-for-UDTF-does-not-work)
* [The number of mappers is less than input splits in Hadoop 2.x](https://github.com/myui/hivemall/wiki/The-number-of-mappers-is-less-than-splits-in-Hadoop-2.x)

# Advanced topics

* [Ensemble learning for stable prediction](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%233-Ensemble-learning)
* [Iterative training using distributed cache (#1 Logistic Regression on a9a dataset)](https://github.com/myui/hivemall/wiki/Iterative-training-using-distributed-cache)
([#2 Classification using Confidence Weight on news20 binary/multiclass dataset](https://github.com/myui/hivemall/wiki/Iteration-training-of-new20-binary-multiclass-classification-with-CW-multiclass-CW))

## Particularly Important Tips
* [Using explicit addBias() for a better prediction](https://github.com/myui/hivemall/wiki/Using-explicit-addBias()-for-a-better-prediction)
* [Use rand_amplify() to get better prediction results](https://github.com/myui/hivemall/wiki/Tips-%231-use-rand_amplify()-instead-of-iterations)
* [Mixing models for a better prediction convergence (MIX server)](https://github.com/myui/hivemall/wiki/How-to-use-Model-Mixing)

## Feature Engineering

* [Feature Scaling](https://github.com/myui/hivemall/wiki/Feature-scaling)
* [Feature Hashing](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-dataset#converting-feature-representation-by-feature-hashing)
* [TF-IDF calculation](https://github.com/myui/hivemall/wiki/TFIDF-calculation)

## Evaluation

1. [Statistical evaluation of a prediction model](https://github.com/myui/hivemall/wiki/Statistical-evaluation-of-a-prediction-model)

## Dataset generation

1. [classification/logistic regression](https://github.com/myui/hivemall/wiki/Logistic-regression-dataset-generation)

# Binary Classification

### a9a binary classification
* [Data preparation](https://github.com/myui/hivemall/wiki/a9a-binary-dataset)

1. [Logistic Regression](https://github.com/myui/hivemall/wiki/a9a-binary-classification-(logistic-regression))
2. [Iterative training using distributed cache](https://github.com/myui/hivemall/wiki/Iterative-training-using-distributed-cache)

### news20 binary classification
* [Data preparation](https://github.com/myui/hivemall/wiki/news20-binary-dataset)

1. [Perceptron, Passive Aggressive](https://github.com/myui/hivemall/wiki/news20-binary-classification-%231-(Perceptron-PA))
2. [CW, AROW, SCW](https://github.com/myui/hivemall/wiki/news20-binary-classification-%232-(CW,-AROW,-SCW))
3. [AdaGradRDA, AdaGrad, AdaDelta](https://github.com/myui/hivemall/wiki/news20-binary-classification-AdaGradRDA-AdaGrad-AdaDelta)

### KDD2010a/b binary classification
* [Data preparation for KDD10a](https://github.com/myui/hivemall/wiki/KDD2010a-binary-classification-dataset)

1. [PA/CW/AROW/SCW](https://github.com/myui/hivemall/wiki/KDD2010a-classification)

* [Data preparation for KDD10b](https://github.com/myui/hivemall/wiki/KDD2010b-binary-classification-dataset)

1. [AROW](https://github.com/myui/hivemall/wiki/KDD2010b-arow-classification)

### Webspam binary classification
* [Data pareparation](https://github.com/myui/hivemall/wiki/webspam-dataset)

1. [PA1,AROW,SCW](https://github.com/myui/hivemall/wiki/webspam-binary-classification)

# Multiclass Classification

### news20 multiclass classification
* [Data preparation](https://github.com/myui/hivemall/wiki/news20-multiclass-dataset)
* [Data preparation for one vs the rest classifiers](https://github.com/myui/hivemall/wiki/news20-multiclass-dataset-(preparation-for-one-vs-the-rest-classifiers))

1. [PA](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%231-(PA))
2. [CW, AROW, SCW](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%232-(CW,-AROW,-SCW))
3. [Ensemble learning](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%233-Ensemble-learning)
4. [one vs the rest classifier](https://github.com/myui/hivemall/wiki/news20-multiclass-classification-%234-one-vs-the-rest-classifier)

# Regression

### E2006 tfidf regression 
* [Data preparation](https://github.com/myui/hivemall/wiki/E2006-tfidf-regression-dataset)

1. [Passive Aggressive, AROW](https://github.com/myui/hivemall/wiki/E2006-tfidf-regression-evaluation-(PA,-AROW))

### KDDCup 2012 track 2 CTR prediction
* [Data preparation](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-dataset)

1. [Logistic Regression, Passive Aggressive](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-(regression))
2. [Logistic Regression with Amplifier](https://github.com/myui/hivemall/wiki/Tips-%231-use-rand_amplify()-instead-of-iterations)
3. [AdaGrad, AdaDelta](https://github.com/myui/hivemall/wiki/KDDCup-2012-track-2-CTR-prediction-AdaGrad-AdaDelta)

# Recommendation

### News20 multiclass related article recommendation
* [Data preparation](https://github.com/myui/hivemall/wiki/news20-multiclass-dataset)

1. [LSH/Minhash](https://github.com/myui/hivemall/wiki/Recommendation-using-Min-wise-LSH-(minhash))

### MovieLens movie recommendation
* [Data preparation](https://github.com/myui/hivemall/wiki/MovieLens-Dataset)

1. [Matrix Factorization](https://github.com/myui/hivemall/wiki/MovieLens-Matrix-Factorization)
2. [10-fold Cross Validation (Matrix Factorization)](https://github.com/myui/hivemall/wiki/MovieLens-10-folds-Cross-Validation)

# Nearest Neighbor

### News20 multiclass similar article search
* [Data preparation](https://github.com/myui/hivemall/wiki/news20-multiclass-dataset)

1. [LSH/Minhash and Brute-Force Search](https://github.com/myui/hivemall/wiki/news20-Nearest-Neighbor-(kNN)-Search)
2. [kNN search using b-Bits Minhash](https://github.com/myui/hivemall/wiki/news20-k-NN-search-using-b-Bits-minhash)