MLTK implements popular tree ensemble methods:
* Random Forests
* [Boosted Trees](#boosted-trees)
* Additive Groves

# Boosted Trees

MLTK supports the following boosting algorithms:
* [Least-squares Regression](#least-squares-regression) (`mltk.predictor.tree.ensemble.brt.LSBoostLearner`)
* [Least-absolute-deviation Regression](#least-absolute-deviation-regression) (`mltk.predictor.tree.ensemble.brt.LADBoostLearner`)
* [Logit Boost](#logit-boost) (`mltk.predictor.tree.ensemble.brt.LogitBoostLearner`)

The output for all learners under `mltk.predictor.tree.ensemble.brt` will produce a `BRT` object (boosted regression tree). The default tree learner for most boosted tree ensemble learners is `mltk.predictor.tree.RegressionTreeLearner`. 

## Least-squares Regression

`LSBoostLearner` only works on regression problems. The following code trains a `BRT` object using standard method.

```java
LSBoostLearner learner = new LSBoostLearner();
learner.setLearningRate(0.01);
learner.setMaxNumIters(1000);
learner.setMaxNumLeaves(30);

BRT brt = learner.build(trainSet);
```

This code trains a `BRT` object using a specific method.

```java
LSBoostLearner learner = new LSBoostLearner();
learner.setLearningRate(0.01);

BRT brt = learner.buildRegressor(trainSet, 1000, 30);
```

## Least-absolute-deviation Regression

`LADBoostLearner` only works on regression problems. The following code trains a `BRT` object using standard method.

```java
LADBoostLearner learner = new LADBoostLearner();
learner.setLearningRate(0.01);
learner.setMaxNumIters(1000);
learner.setMaxNumLeaves(30);

BRT brt = learner.build(trainSet);
```

This code trains a `BRT` object using a specific method.

```java
LADBoostLearner learner = new LADBoostLearner();
learner.setLearningRate(0.01);

BRT brt = learner.buildRegressor(trainSet, 1000, 30);
```

## Logit Boost

`LogitBoostLearner` only works on classification problems. In `LogitBoostLearner`, the tree learner must be robust tree learner. The following code trains a `BRT` object using standard method. 

```java
RobustRegressionTreeLearner rtLearner = new RobustRegressionTreeLearner();
rtLearner.setConstructionMode(Mode.NUM_LEAVES_LIMITED);
rtLearner.setMaxNumLeaves(30);

LogitBoostLearner learner = new LogitBoostLearner();
learner.setLearningRate(0.01);
learner.setMaxNumIters(1000);
learner.setTreeLearner(rtLearner);

BRT brt = learner.build(trainSet);
```

This code trains a `BRT` object using a specific method.

```java
RobustRegressionTreeLearner rtLearner = new RobustRegressionTreeLearner();
rtLearner.setConstructionMode(Mode.NUM_LEAVES_LIMITED);
rtLearner.setMaxNumLeaves(30);

LogitBoostLearner learner = new LogitBoostLearner();
learner.setLearningRate(0.01);
learner.setTreeLearner(rtLearner);

BRT brt = learner.buildClassifier(trainSet, 1000);
```

For binary classification problems, it is possible to use AUC as the metric to select the best model on a validation set.

```java
RobustRegressionTreeLearner rtLearner = new RobustRegressionTreeLearner();
rtLearner.setConstructionMode(Mode.NUM_LEAVES_LIMITED);
rtLearner.setMaxNumLeaves(30);

LogitBoostLearner learner = new LogitBoostLearner();
learner.setLearningRate(0.01);
learner.setTreeLearner(rtLearner);

BRT brt = learner.buildBinaryClassifier(trainSet, validSet, 1000, new AUC());
```