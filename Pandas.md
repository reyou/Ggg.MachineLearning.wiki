***
* https://en.wikipedia.org/wiki/Pandas_(software)
* https://pandas.pydata.org
* http://docs.continuum.io/anaconda/install/windows/
* http://docs.anaconda.com/anaconda/user-guide/getting-started/
* https://medium.com/@GalarnykMichael/setting-up-pycharm-with-anaconda-plus-installing-packages-windows-mac-db2b158bd8c
***
The simplest way to install not only pandas, but Python and the most popular packages that make up the **SciPy stack (IPython, NumPy, Matplotlib, …) is with Anaconda**, a cross-platform (Linux, Mac OS X, Windows) Python distribution for data analytics and scientific computing.
***
* http://pandas.pydata.org/pandas-docs/stable/install.html  
You should consider upgrading via the 'python -m pip install --upgrade pip' command.
```
$ python -m pip install --upgrade pip
```
```
$ pip3 install pandas
$ pip3 install pytest
$ pip3 install numexpr
$ pip3 install bottleneck
```
***
### Windows
The next step is to create a new conda environment. A conda environment is like a **virtualenv** that allows you to specify a specific version of Python and set of libraries. Run the following commands from a terminal window:
```
activate name_of_my_env
activate gggenv
```
***
### VS Code

![](https://res.cloudinary.com/foodception/image/upload/v1539870774/Ggg.Github/Ggg.MachineLearning/vs_code.png)

***
### PyCharm Setup

* https://www.jetbrains.com/help/pycharm/conda-support-creating-conda-virtual-environment.html
* https://stackoverflow.com/questions/47624777/pycharm-anaconda-installation-is-not-found

![](https://res.cloudinary.com/foodception/image/upload/v1539399884/Ggg.Github/Ggg.MachineLearning/conda.png)
![](https://res.cloudinary.com/foodception/image/upload/v1539400212/Ggg.Github/Ggg.MachineLearning/anaconda.jpg)
*** 
pandas is equipped with an exhaustive set of unit tests, covering about 97% of the codebase as of this writing. To run it on your machine to verify that everything is working (and that you have all of the dependencies, soft and hard, installed), make sure you have pytest and run:
```
import pandas as pd
pd.test()
```
***
### DataFrame
Two-dimensional size-mutable, potentially heterogeneous tabular data structure with labeled axes (rows and columns). Arithmetic operations align on both row and column labels. Can be thought of as a dict-like container for Series objects. **The primary pandas data structure**.
```
import pandas as pd
import numpy as np

dates = pd.date_range('20130101', periods=6)
df = pd.DataFrame(np.random.randn(6, 4), index=dates, columns=list('ABCD'))
print("df.index:")
print(df.index, "\n")
```
```
df.index:
DatetimeIndex(['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04',
               '2013-01-05', '2013-01-06'],
              dtype='datetime64[ns]', freq='D') 
```
***