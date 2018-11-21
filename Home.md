***
### UCI Machine Learning Repository  
https://archive.ics.uci.edu/ml/index.php 
***
Open Neural Network Exchange (ONNX, also see https://onnx.ai/) format, an open source standard for representing deep learning models that enables models to be ported between frameworks. Caffe2, PyTorch, Microsoft Cognitive Toolkit (CNTK), Apache MXNet, and other tools are developing ONNX support, and a long list of part‐ ners such as AMD, Nvidia, IBM, Intel, and AWS have announced support. ONNX is the first step toward an open ecosystem in which AI developers can easily move between state-of-the-art tools and choose the combination that is best for them.
***
Typical steps in a machine learning project:  
![](https://s22.postimg.cc/eyozjfgtt/image.png)

**Data collection**— First, the data needs to be gathered from various sources. The
sources can be log files, database records, signals coming from sensors, and so
on. Spark can help in loading the data from relational databases, CSV files,
remote services, and distributed file systems like HDFS, or from real-time
sources using Spark Streaming.

**Data cleaning and preparation**— Data is not always available in a structured format
appropriate for machine learning (text, images, sounds, binary data, and so
forth), so you need to devise and carry out a method of transforming this
unstructured data into numerical features. Additionally, you need to handle
missing data and the different forms in which the same values can be entered
(for example, “VW” and “Volkswagen” are the same carmaker). Often data also
needs to be scaled so that all dimensions are of comparable ranges.

**Data analysis and feature extraction**— Next you analyze the data, examine its corre-
lations, and visualize them (using various tools) if necessary. (The number of
dimensions might be reduced in this step if some of them don’t bring any extra
information, for example, if they are redundant.) You then choose the appro-
priate machine learning algorithm (or set of algorithms) and split the data into
training and validation subsets—this is important because you would like to see
how the model behaves on the data not seen during the training phase. Or you
decide on a different cross-validation method, where you continuously split the
data set into different training and validation data sets and average the results
over the rounds.

**Training the model**— Here you train a model by running an algorithm that learns
a set of algorithm-specific parameters from the input data.

**Model evaluation**— You then put the model to use on the validation data set and
evaluate its performance according to some criteria. At this point, you may
decide you need more input data or that you need to change the way features
were extracted. You may also change the feature space or switch to a different
model. In any of these cases, you would go back to step 1 or step 2.

**Using the model**— Finally, you deploy the built model to the production environ-
ment of your website.

***

## Supervised learning 
is used for many practical machine learning problems today,
such as spam detection, speech and handwriting recognition, computer vision, and
more. A **spam-detection algorithm**, for example, is trained on examples of emails
manually marked as spam or not spam (labeled data) and learns how to classify future
emails.

The typical **supervised learning** tasks are regression and classification.

**Regression** attempts to predict the values of continuous output variables based on a
set of input variables. 

**Classification** aims to classify sets of inputs into two or more
classes (discrete output variables). Both regression and classification models are trained
based on a set of inputs with known outputs—where known outputs are the output
variables values or classes, which are supervised problems.

## Unsupervised learning 
is also a powerful tool that is is widely used. Among other
purposes, it’s used for discovering structure within data—for example, groups of simi-
lar items known as clusters)—anomaly detection, image segmentation, and so on.

A typical unsupervised learning task is **clustering**. With clustering, the goal of
the algorithm is to discover dense regions, called clusters, in the input data by analyz-
ing similarities between the input examples. There are no known classes used as a ref-
erence.

***
https://stats.stackexchange.com/a/8077/218402  
**Pearson** benchmarks linear relationship, **Spearman** benchmarks monotonic relationship (few infinities more general case, but for some power tradeoff).

So if you assume/think that the relation is linear (or, as a special case, that those are a two measures of the same thing, so the relation is y=1⋅x+0) and the situation is not too weird (check other answers for details), go with Pearson. Otherwise use Spearman.

### underfit (left), overfit (right) and fit nicely (middle)
high bias (it’s underfitted) or high variance (it’s overfitted)  

Generally, overfitting occurs when the ratio of model complexity and training set size gets large. If you have a complex model, but also a relatively large training set, overfitting is less likely to occur.

![](https://s22.postimg.cc/8yyxqy1cx/image.png)

***

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/machine%20learning%20c%20artificial%20intelligence.PNG)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/the%20problem%20of%20predicting%20annual%20income.PNG)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/training%20data%20set%20and%20a%20test%20data%20set.PNG)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/the%20problem%20of%20predicting%20annual%20income%202.PNG)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notess/Bias-Variance%20Tradeoff.PNG)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/gradient%20descent.png)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/overfitting%20and%20underfitting.PNG)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/scikit-learn%20algorithm%20cheat-sheet.png)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/single%20neuron%20perceptron.PNG)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/solving%20XOR%20with%20a%20Neural%20Net.png)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/Backpropagation.PNG)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/association%20rule.png)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/discriminant.png)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/Family%20Cars%20training%20set.png)  

![](https://github.com/reyou/Ggg.MachineLearning/blob/master/notes/Vapnik-Chervonenkis%20(VC)%20Dimension.PNG)  

***