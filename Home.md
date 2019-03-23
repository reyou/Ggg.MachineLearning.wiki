### Experience, Task, Performance

![](https://i.imgur.com/sBneN3T.png)

**The whole point of machine learning is to predict things based on patterns and other factors it has been trained with**. It can be anything; **housing prices based on zip code** and number of bedrooms, likelihood of a **flight delay based on time of year and weather**, tagging of objects or people in pictures etc.

### Overfitting 
https://en.wikipedia.org/wiki/Overfitting

In statistics, overfitting is "**the production of an analysis that corresponds too closely or exactly to a particular set of data, and may therefore fail to fit additional data or predict future observations reliably**".
 
An **overfitted model** is a **statistical model** that contains more parameters than can be justified by the data. The essence of overfitting is to have unknowingly extracted some of the residual (of, relating to, or remaining as a residue; **left over**;) variation (i.e. the noise) as if that variation represented underlying model structure.

**Underfitting** occurs when a statistical model **cannot adequately capture the underlying structure of the data**. An underfitted model is a model where some parameters or terms that would appear in a correctly specified model are missing.  Underfitting would occur, for example, **when fitting a linear model to non-linear data**. Such a model will tend to have poor predictive performance.

### Difference between Linear and Non-linear Data Structure
* https://techdifferences.com/difference-between-linear-and-non-linear-data-structure.html

![](https://techdifferences.com/wp-content/uploads/2018/07/linear-vs-non-linear-data-structure.jpg)

The examples included in the **linear data structure** are **array, stack, queue, linked list**, etc. An array is a group of a definite number of homogeneous elements or data items. Stack and queue are also an ordered collection of the elements like an array but there is a special condition where stack follows LIFO (Last in first out) order and queue employ FIFO (First in first out) to insert and delete the elements. Lists can be defined as a set of variable number data items.

**Non-linear data structure** does not arrange the data consecutively rather it is arranged in sorted order. In this, the data elements can be attached to more than one element exhibiting the hierarchical relationship which involves the relationship between the child, parent, and grandparent. In the non-linear data structure, the **traversal of data elements and insertion or deletion are not done sequentially**. 

The non-linear data structure utilizes the memory efficiently and does not require the memory declaration in advance. There are the two common examples of the non-linear data structure – **tree and graph**. A tree data structure organizes and stores the data elements in a hierarchical relationship.

### Batch normalization
https://en.wikipedia.org/wiki/Batch_normalization

Batch normalization is a **technique for improving the performance and stability of artificial neural networks**. It is a technique to provide any layer in a neural network with inputs that are zero mean/unit variance. It is used to normalize the input layer by adjusting and scaling the activations.

### Rectifier (neural networks)
https://en.wikipedia.org/wiki/Rectifier_(neural_networks)

In the context of artificial neural networks, the rectifier is an activation function defined as the positive part of its argument.

### Convolutional neural network
https://en.wikipedia.org/wiki/Convolutional_neural_network


### Deep Learning
In deep learning, a convolutional neural network is a **class of deep neural networks**, most commonly applied to analyzing **visual imagery**. CNNs use a variation of **multilayer perceptrons** designed to require minimal preprocessing.

Most deep learning models are based on **artificial neural networks**. A neural network is essentially layers upon layers of nodes that are connecting to each other in some goddamned magical way. When you have more than 1 or 2 layers between your input and output layers, you have a deep network! What is really cool is that when you train the network, it somehow figures out how to organize itself to recognize faces (for example). It might assign the **first layer** into pixel grouping, **the second** into edge detection, **the third** into nose understanding, and so on… but it figures it out all by itself. 

![](https://cdn-images-1.medium.com/max/800/1*YjudcmA5OOxIKnweYzThFg.jpeg)

***
* https://towardsdatascience.com/no-machine-learning-is-not-just-glorified-statistics-26d3952234e3
* https://homes.cs.washington.edu/~pedrod/papers/cacm12.pdf

A professor of computer science at the University of Washington, laid out three components that make up a machine learning algorithm: representation, evaluation, and optimization.

### Representation 
involves the transformation of inputs from one space to another more useful space which can be more easily interpreted. Think of this in the context of a Convolutional Neural Network. **Raw pixels are not useful** for distinguishing a dog from a cat, so we **transform them to a more useful representation** (e.g., logits from a softmax output) which can be interpreted and evaluated.

### Evaluation 
is essentially the **loss function**. How effectively did your algorithm transform your data to a more useful space? How closely did your softmax output resemble your one-hot encoded labels (**classification**)? Did you correctly predict the next word in the unrolled text sequence (text **RNN**)? How far did your latent distribution diverge from a unit Gaussian (**VAE**)? These questions tell you **how well your representation function is working**; more importantly, they define what it will learn to do.

### Optimization 
is the last piece of the puzzle. Once you have the **evaluation component**, you can **optimize the representation function** in order to improve your evaluation metric. In neural networks, this usually means using some variant of stochastic gradient descent to update the **weights and biases** of your network according to some defined loss function. And voila! You have the world’s best image classifier (at least, if you’re Geoffrey Hinton in 2012, you do).

#### stochastic
a stochastic method observes **random occurrences** (samples) generated by some probability distribution function in practice, **digital computers usually do not model ideal stochastic processes**, since most random-number generators actually generate a fixed sequence of values, which may even repeat at some point (hence, they are dubbed pseudo-random number generators ) nevertheless, they do a sufficient job for most **monte carlo simulation purposes**; monte carlo is another term for stochastic modeling (compare to deterministic ); 

### probability distribution
* https://en.wikipedia.org/wiki/Probability_distribution_function

A probability distribution function is some function that may be used to define a particular probability distribution. Depending upon which text is consulted, the term may refer to:

1. a cumulative distribution function,
1. a probability mass function
1. a probability density function.

The similar term probability function may mean any of the above and, in addition, a probability measure function, as in a probability space, where the domain of the function is the set of events.

### monte carlo simulation
* https://en.wikipedia.org/wiki/Monte_Carlo_method

Monte Carlo methods are a broad **class of computational algorithms** that rely on repeated random sampling to obtain numerical results. Their essential idea is using randomness to solve problems that might be deterministic in principle. 

### deterministic
**having each state depend only on the immediately previous state**, as opposed to having some states depend on backtracking where there may be multiple possible next actions and no way to choose between them except by trying each one and backtracking upon failure;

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

### Classification
* https://towardsdatascience.com/understand-these-4-advanced-concepts-to-sound-like-a-machine-learning-master-d32843840b52

**Classification** aims to classify sets of inputs into two or more
classes (discrete output variables). Both regression and classification models are trained
based on a set of inputs with known outputs—where known outputs are the output
variables values or classes, which are supervised problems.

A lot of good implementations of machine learning are actually classifiers. 
Is an article **fake news or real news**, is this image of a leaf a palm frond, 
a maple leaf or poison oak, is this sentence a run on sentence or not, etc.

**The key thing to know is that you have to follow some basic rules when you train a classifier**, otherwise it won’t work good.

1. **Your training data has to be balanced**. That means you have to have the **same number of pictures of cats as you do of dogs**. If you try and train a model with uneven classes, it will naturally become **more biased** towards the class **with more examples**.
1. The model isn’t going to just figure out which examples are wrong. **Your training data has to be squeaky clean**. If you have some examples of dogs in your cats folder then you’re really screwing yourself over. Go and move those photos to the dogs folder now.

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