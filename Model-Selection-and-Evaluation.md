# Contents
* [Model Selection](#model-selection)
* [Model Evaluation](#model-evaluation)

# Model Selection

When a learner is a subclass of `mltk.predictor.HoldoutValidatedLearner`, it allows to specify the validation set and the metric so that the best model will be found on the validation set according to the metric during the training.

Alternatively, MLTK also supports cross validation using `mltk.core.processor.InstancesSplitter`.

# Model Evaluation

## Evaluating Models from Command Line

MLTK uses `mltk.predictor.evaluation.Evaluator` class. To evaluate models from command line, use the following command:

```
$ java mltk.predictor.evaluation.Evaluator
```

It should output a message like this:

```
Usage: mltk.predictor.evaluation.Evaluator
-d	data set path
-m	model path
[-r]	attribute file path
[-e]	AUC (a), Error (c), Logistic Loss (l), MAE(m), RMSE (r) (default: r)
```

Currently MLTK supports area-under-curve (AUC), classification error (Error), logistic loss (Logistic Loss), log loss (Log Loss), mean absolute error (MAE) and root-mean-squared error (RMSE).

Some learners support customized metric, such as `LogitBoostLearner`. In command line, `-e AUC` will use AUC as metric while `-e LogLoss:true` will use log loss as metric. Note `:` is used to separate parameters; the first part is the metric name and followed by `:` is optional parameters. Here `LogLoss:true` will use the raw score to compute log loss (default is to use probability to compute log loss).

## Evaluating Models in Java Code

The following code builds a L1-regularized linear model and evaluate the classification error on a held-out test set:

```java
LassoLearner learner = new LassoLearner();
GLM glm = learner.buildClassifier(trainSet, 100, 0.01);

double error = Evaluator.evalError(glm, testSet);
```