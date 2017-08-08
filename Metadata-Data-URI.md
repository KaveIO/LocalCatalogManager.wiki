Each  metadata must have data URI. It determinate what kind of data is described in the metadata and where.

## 1. URI format  
\<data type>://\<storage name>/\<path to the data item>\<data item name>  

## 2. URI elements  

### \<data type>
could be any of supported data types. Currently supported data types are  

- csv - one or more csv files on the local file system.
- json - one or more json files on the local file system.
- hive  - one or more hive tables  
- mongo - one or more mongo collections  
- hdfsfile - binary file. It could be any type of file  stored on hdfs  
- s3file  - binary file. It could be any type of file  stored on Amazon s3  
- file - binary file stored on the local file system  

### \<storage name>  
name of existing storage which contains the actual data. It is very important the storage  type to be exactly the same as \<data type>.  

### \<path to the data item>  
relative path to the storage. This item could be used only with the file-based data : csv, json,  s3file, hdfsfile and file.  

### \<data item name>  
name of the data item. In case if this is a file you must add the extension. It could be also mongo collection or hive table. In case you want to describe multiple files with one row  the \<data item name> could contain wildcard symbol - *. In this case all data items that the pattern will be used during enrichment. The woldcard * symbol means anything.

## 3. Examples
  
hive://hiveStorage/table1   - just a single hive table.

csv://localFileStorage/kpmg/lcm/test/*.csv  -  If localFileStorage point to /tmp
Then this uri describe all the csv files in "/tmp/kpmg/lcm/test/" directory. 

## Note: using wildcard

 - The only allow wildcard symbol is  *   
 - No patters and regexes are supported.  
 - The wildcard symbol currently is allowed only in the \<data item name>.  
 - The wildcard symbol can not be used in \<path to the data item>.  

