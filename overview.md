### What is LocalCatalogManager(LCM) 
LocalCatalogManager is application which allows sharing, transfer and transformation of different types of data.  
To achieve this  the LocalCatalogManager use MetaData: "a set of data that describes and gives information about other data".


### Key Features

 1. Transfer of big amounts of data. It is tested with gigabytes but there is no limit. It is possible to transfer unstructured data(binary files) from one type of storage to another. For example a file that is on the local file system could be moved to HDFS or S3 file systems and and vise versa.
  
 2. Transformation of data. You can transform different formats of structured data. That means that you can transform file  based information i.e. csv  to  SQL  or NoSQL data stores i.e. HIVE(MySQL), MongoDB and vise versa.  
  Current transformation matrix:  
  CSV, JSON, MongoDB, Hive <-> CSV, JSON, MongoDB, Hive
 
 3. Precise sharing of data. You can described a single piece of data and share it. If you prefer you can described a bunch of files and share them together. For example you can describe all the files in certain directory on your file system from given type and share them. You can share just one collection from MongoDB instead of giving read access to the whole MongoDB server. Currently sharing is "unlimited"  i.e. sharing of one piece of data means that it is shared with everyone who has access to your LCM. It is planned to be developed "personal sharing"  which means that one piece of data would be shared just with one particular user.


### How it works?

![LCM-overview](images/LCM-overview.png)

To trigger a transfer you need  to execute several step.
On the source LCM you need to create a storage, create a metadata and wait until metadata is enriched. On the destination LCM you need to create a storage, create definition of remote LCM and then trigger the transfer.

In [this article](End-User-guide) you can find more detailed information how to trigger data transfer.
