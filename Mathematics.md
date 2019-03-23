### Bayes Theorem
* Title:	Bayes' Theorem - The Simplest Case - YouTube
  * Url:	https://www.youtube.com/watch?v=XQoLVl31ZfQ

This is another rule or theorem which is useful when we know the probability of an event of interest P(A), the
conditional probability for another event based on our event of interest P(B | A) and we want to determine
the conditional probability of our event of interest given the other event has taken place P(A | B). This can be
defined mathematically using the following expression.

![](https://i.imgur.com/mM6u5m2.png)

### Conditional Probability
* Title:	Conditional probability and combinations | Probability and Statistics | Khan Academy - YouTube
  * Url:	https://www.youtube.com/watch?v=xw6utjoyMi4

The conditional probability rule is used when we want to determine the probability that an **event is going to**
**take place, such that another event has already taken place**. This is mathematically represented as follows.

![](https://i.imgur.com/PUh0PJG.png)

### Marginal Probability
* Title:	Marginal distribution and conditional distribution | AP Statistics | Khan Academy - YouTube
  * Url:	https://www.youtube.com/watch?v=CAXQvTKP8sg

The marginal probability rule is used when we already have the probability distribution for a set of random
variables and **we want to compute the probability distribution for a subset of these random variables**. For
discrete random variables, we can define marginal probability as follows.

![](https://i.imgur.com/GwQfJzp.png)

### Probability Density Function
* Title:	Probability density functions | Probability and Statistics | Khan Academy - YouTube
  * Url:	https://www.youtube.com/watch?v=Fvi9A_tEmXQ

A probability density function, also known as PDF, is a **probability distribution over continuous random**
**variables**. Popular examples include the normal, uniform, and student’s T distributions.

### Probability Mass Function
* Title:	Introduction to discrete probability distributions - YouTube
  * Url:	https://www.youtube.com/watch?v=mrCxwEZ_22o

A probability mass function, also known as **PMF**, is a **probability distribution over discrete random variables**.
Popular examples include the **Poisson and binomial distributions**.

### Probability Distribution
* Title:	Constructing a probability distribution for random variable | Khan Academy - YouTube
  * Url:	https://www.youtube.com/watch?v=cqK3uRoPtk0

A probability distribution is a **distribution or arrangement that depicts the likelihood of a random variable**
**or variables** to take on each of its probable states. There are usually two main types of distributions based on
the variable being **discrete or continuous**.

### Random Variable
Used frequently in probability and uncertainty measurement, a random variable is basically a variable that
can take on various values at random. These variables can be of discrete or continuous type in general.

### Singular Value Decomposition
* Title:	Lecture 47 — Singular Value Decomposition | Stanford University - YouTube
  * Url:	https://www.youtube.com/watch?v=P5mlg91as1c

The process of singular value decomposition, also known as SVD, is another matrix **decomposition or**
**factorization** process such that we are able to **break down a matrix to obtain singular vectors and singular**
**values**. Any real matrix will **always be decomposed by SVD even if eigen decomposition may not be**
**applicable** in some cases. Mathematically, SVD can be defined as follows. Considering a matrix M having
dimensions m x n such that m denotes total rows and n denotes total columns, the SVD of the matrix can be
represented with the following equation.

![](https://i.imgur.com/cRfyR8M.png)

### Eigen Decomposition

* Title:	Linear Algebra 18a: Introduction to the Eigenvalue Decomposition - YouTube
  * Url:	https://www.youtube.com/watch?v=HWnCv4iHCDc
* Title:	Introduction to eigenvalues and eigenvectors | Linear Algebra | Khan Academy - YouTube
  * Url:	https://www.youtube.com/watch?v=PhfbEr2btGQ

This is basically a matrix decomposition process such that we decompose or break down a matrix into a
set of eigen vectors and eigen values. The eigen decomposition of a matrix can be mathematically denoted
by M = V diag(λ) V -1 such that the matrix M has a total of n linearly independent eigen vectors represented
as {v (1) , v (2) , …, v (n) } and their corresponding eigen values can be represented as {λ 1 , λ 2 , …, λ n }. The matrix V consists of one eigen vector per column of the matrix i.e., V = [v (1) , v (2) , …, v (n) ] and the vector λ consists of all the eigen values together i.e., λ = [λ 1 , λ 2 , …, λ n ].

An eigen vector of the matrix is defined as a non-zero vector such that on multiplying the matrix by the
eigen vector, the result only changes the scale of the eigen vector itself, i.e., the result is a scalar multiplied by
the eigen vector. This scalar is known as the eigen value corresponding to the eigen vector. Mathematically
this can be denoted by Mv = λv where M is our matrix, v is the eigen vector and λ is the corresponding eigen
value.



![](https://i.imgur.com/2wnCCu9.png)
### Norm
* Title:	Gentle Introduction to Vector Norms in Machine Learning
  * Url:	https://machinelearningmastery.com/vector-norms-machine-learning/

The norm is a measure that is **used to compute the size of a vector** often also defined as the **measure of**
**distance from the origin to the point denoted by the vector**. Mathematically, the pth norm of a vector is
denoted as follows.

![](https://i.imgur.com/EL3rfLD.png)

Such that p ≥ 1 and p ∈ R. Popular norms in Machine Learning include the L 1 norm used extensively in Lasso
regression models and the L 2 norm, also known as the Euclidean norm, used in ridge regression models.

### Tensor
You can think of a tensor as a **generic array**. Tensors are basically arrays with a **variable number of axes**.
An element in a three-dimensional tensor T can be denoted by T x,y,z where x, y, z denote the three axes for
specifying element T.

![](https://i.imgur.com/o6eQ6Hw.png)

### Matrix
A matrix is a two-dimensional structure that basically holds numbers. It’s also often referred to as a **2D array**.

```
In [3]: m = np.array([[1, 5, 2],
...: [4, 7, 4],
...: [2, 0, 9]])
```

### Vector
A vector is defined as a structure that **holds an array of numbers** which are arranged in order. This basically
means the order or **sequence of numbers in the collection is important**. Vectors can be mathematically
denoted as x = [x 1 , x 2 , …, x n ], which basically tells us that x is a one-dimensional vector having n elements in
the array. Each element can be referred to using an array index determining its position in the vector. The
following snippet shows us how we can represent simple vectors in Python.

```
In [1]: x = [1, 2, 3, 4, 5]
```

### Scalar
A scalar usually **denotes a single number** as opposed to a collection of numbers. A simple example might be
**x = 5 or x ∈ R**, where x is the scalar element pointing to a single number or a real-valued single number.