**# Please follow below given link to install SPARK on windows and use it with Jupyter Notebook**

https://medium.com/@GalarnykMichael/install-spark-on-windows-pyspark-4498a5d8d66c

**Running SPARK through CMD**

pyspark --master local[2]

    a) master will tell cluster manager that spark is suppose to use.
    b) because we are running spark in local machine , we are telling spark to run it with 2 threads.
    c) so because of local[2] spark will run 2 parallel processes for us.

This will invoke spark to run it in Jupyter Notebook.

You can check it by giving "sc" command in Jupyter.

