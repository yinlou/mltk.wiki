MLTK currently supports building low-dimensional additive components in GAMs:
* [GAM](#gam)
* [GA<sup>2</sup>M](#ga2m)

# GAM
GAM works on both classification and regression problems. The following code trains a `GAM` object using standard method. The base learner is a tree ensemble with 100 trees of at most 3 leaves.

```java
GAMLearner learner = new GAMLearner();
learner.setBaseLearner("tr:3:100");
learner.setMaxNumIters(100);
learner.setLearningRate(0.01);
learner.setTask(Task.REGRESSION);
learner.setMetric(new RMSE());

GAM gam = learner.build(trainSet);
```

# GA<sup>2</sup>M
GA<sup>2</sup>M works on both classification and regression problems. The following code takes a `GAM` object and learn pairwise feature interactions on the (f1, f2), (f2, f3), (f1, f3).

```java
List<IntPair> terms = new ArrayList<>();
terms.add(new IntPair(0, 1));
terms.add(new IntPair(1, 2));
terms.add(new IntPair(0, 2));

GA2MLearner learner = new GA2MLearner();
learner.setGAM(gam);
learner.setMaxNumIters(100);
learner.setTask(Task.REGRESSION);
learner.setMetric(metric);
learner.setPairs(terms);
learner.setLearningRate(0.01);

GAM gam = learner.build(trainSet);
```

Note that current MLTK only supports feature interactions on binned and nominal attributes. Numeric attributes should be [discretized](Dataset-Transformation#discretization) and convert them into binned attributes. It is recommended to discretize all the features before building `GAM`.