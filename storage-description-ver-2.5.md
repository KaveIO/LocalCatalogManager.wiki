## Sample
```javascript
{  
   "name":"s3fileStorage",
   "type":"s3file",
   "enrichment-properties":{  
      "cron-expression":"  0 0 0 * * ?",
      "collected-properties":[  
         "accessibility",
         "size",
         "structure",
         "last-time-scanned-at",
         "last-time-scanned-time"
      ]
   },
   "options":{  
      "bucket":"kpmg-lcm-0123456789abcdef-s3filestorage"
   },
   "status" : "ACCESIBLE:OK."
   "credentials":{  
      "aws-access-key":"9843843jkdhgdedeiurege",
      "aws-secret-access-key": "3M6a2tdddizScNtkEG9yGhfNZQxwxhY/EYbxr71dede2134344kSlKI2Eune7tidhz23423sI6r8vh9Xwi1e"
   }
}


```

## Storage Sections

**name:** meaningful unique name  

**type**: One of the following: hive, csv, json, s3file, file, mongo  

**options**: This field is specific to each data storage type.
Samples for
**csv** : {"path" : "/tmp"}  
**hive** : 
```javascript
{  
   "database":"sample",
   "url":"jdbc:hive2://10.191.0.1:10000",
   "driver":"org.apache.hive.jdbc.HiveDriver"
}
``` 

Do not forget to update the "database" with the name and url with access url. The "driver" is not be changed usually.  
json : {"path" : "/tmp"}  
mongo :  { "database" : "lcm", "hostname" : "localhost", "port" : "27017" }  
file :{"path" : "/tmp"}  
s3file :{ "bucket" : "kpmg-lcm-ddd0123456789abcdef-s3filestorage" }  

**credentials**: This section contains credentials for the data store when is needed.
For csv, json  and file is not needed.  
For 'mongo', 'hive' the pattern is:  {"username": "your_username" , "password" : "your_password"}   
For 's3file' the pattern is: { "aws-access-key" : "acess_key", "aws-secret-access-key" : "your_secret_key" }  

**status**: This section describe the last storage connections status. In could be "ACCESIBLE" or "INACCESIBLE" +  error message. You should not enter this field during the storage creation. This field is filled when you press "tesst connection" button from the UI.

**enrichment-properties** : The enrichment properties are not mandator, but if it exists all the metadatas that belongs to the storage will be enriched with the settings except if any metadata has personal enrichment settings.

sample: { "cron-expression" : " 0 0 * * * ?", "collected-properties" : [ "accessibility", "size", "structure", "last-time-scanned-at", "last-time-scanned-time" ] }

* **cron-expression**:  calid cron expression which determinates how often the entity will be enriched
* **collected-properties**:  list of properties which will be collected during enrichment process.