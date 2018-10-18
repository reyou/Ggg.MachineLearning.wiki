***
### Getting Started
* Open Anaconda
* Environments > `<Environment>` > Open Terminal
* `$ jupyter notebook`
* http://localhost:8889/tree
***
### Example
```
import pandas as pd
import numpy as np
ts = pd.Series(np.random.randn(1000),
               index=pd.date_range('1/1/2000', periods=1000))
ts = ts.cumsum()
ts.plot()
```

![](https://res.cloudinary.com/foodception/image/upload/v1539873060/Ggg.Github/Ggg.MachineLearning/jupyter_notebook.png)

***