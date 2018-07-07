**************************Spark**************************

**spark-shell		#To invoke spark in HDP for scala**

**pyspark			# For pyspark**

**pyspark --master yarn**

orderItems = sc.textFile("/data/retail_db/order_items/order_items.txt")

**Will show first record**
>>> orderItems.first()

**To check first 10 records**
>>> for i in orderItems.take(10): print(i)

**--------------------Creating RDD from a list-----------------**

>>> l = range(1,1000)

>>> type(l)
<type 'list'>

>>> lRDD = sc.parallelize(l)

>>> type(lRDD)
<class 'pyspark.rdd.RDD'>

**Take data from local file and create collection of local data , convert it into RDD:-**

>>> productsRAW = open("/root/data/retail_db/products/products.txt").read().splitlines()

>>> type(productsRAW)
<type 'list'>

>>> products_RDD = sc.parallelize(productsRAW)

>>> type(products_RDD)
<class 'pyspark.rdd.RDD'>

**Now we can perform below given tasks on RDD:-**

>>> products_RDD.first()

>>> products_RDD.take(100)

>>> products_RDD.count()

**NOTE:- Final Result Will be:- **
		**Only use of .read() will split records like :- **
		
		['1', ',', '2', ',', 'Q', 'u', 'e', 's', 't', ' ']
		
		**You can read the whole file and split lines using str.splitlines:-**
		temp = file.read().splitlines() :- 
	   
		1,2,Quest Q64 10 FT. x 10 FT. Slant Leg Instant 
                U,,59.98,http://images.acmesports.sports/Quest+Q64+10+FT.+x+10+FT.+Slant+Leg+Instant+Up+Canopy






