***
* https://en.wikipedia.org/wiki/Pandas_(software)
* https://pandas.pydata.org
* http://docs.continuum.io/anaconda/install/windows/
* http://docs.anaconda.com/anaconda/user-guide/getting-started/
* https://medium.com/@GalarnykMichael/setting-up-pycharm-with-anaconda-plus-installing-packages-windows-mac-db2b158bd8c
***
The simplest way to install not only pandas, but Python and the most popular packages that make up the **SciPy stack (IPython, NumPy, Matplotlib, …) is with Anaconda**, a cross-platform (Linux, Mac OS X, Windows) Python distribution for data analytics and scientific computing.
***
http://pandas.pydata.org/pandas-docs/stable/install.html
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
### PyCharm Setup
![](https://res.cloudinary.com/foodception/image/upload/v1539399884/Ggg.Github/Ggg.MachineLearning/conda.png)
![](https://res.cloudinary.com/foodception/image/upload/v1539400212/Ggg.Github/Ggg.MachineLearning/anaconda.jpg)
***
pandas is equipped with an exhaustive set of unit tests, covering about 97% of the codebase as of this writing. To run it on your machine to verify that everything is working (and that you have all of the dependencies, soft and hard, installed), make sure you have pytest and run:
```
import pandas as pd
pd.test()
```
***
