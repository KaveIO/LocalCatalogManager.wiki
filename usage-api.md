### Prerequisites:

1. The latest version of Docker
2. Java 1.8

### On source Machine(A) 

**1. Go to "lcm-packaging/src/main/scripts"**  
**2. Execute  "start-dockerized-mongo.sh"  **
**3. When #2 is finished execute "open-mongo-shell-on-dockerized-mongo.sh"**  
**4. When the mongo console is opened  type "use lcm".**  
**5. Insert storage like this:**  

For CSV storage:  
"db.storage.insert({"name": "local", "type": "csv", "options":[{"storagePath":"/tmp"}]})"  
Here it is important to replace the the name and storagePath must point to the actual place where csvs are located.

For Hive storage:  
"db.storage.insert({"name": "remote-hive", "type": "hive", "options":[{"username": "hive", "password" : "hive", "database": "default", "url": "jdbc:hive2://10.191.30.201:10000", "driver" : "org.apache.hive.jdbc.HiveDriver"}]})"  
Do not forget to set the actual values for: "name", "username", "password","database" and replace the actual address in "url".  


**6. Insert Metadata:**  
For CSV data:
db.metadata.insert({"name":"csvExample", "data": { "uri": "csv://local/mock.csv","options" : { "table-description" : { "columns" : {"gender" : {}, "last_name": {}, "id": {}, "ip_address": {}, "first_name": {}, "email": {} }}}}})

For Hive(SQL Like)
db.metadata.insert({"name":"csvExample", "data": { "uri": "csv://local/mock.csv","options" : { "table-description" : { "columns" : {"gender" : {"type" : "VARCHAR", "size" : "10"}, "last_name": {}, "id": {}, "ip_address": {}, "first_name": {}, "email": {} }}}}})

"type" could be any type string which is specific to metamodel [ColumnType](https://github.com/apache/metamodel/blob/master/core/src/main/java/org/apache/metamodel/schema/ColumnType.java). "size" is  needed only for some types as VARCHAR and DECIMAL.


### On destination(called  B) machine make steps from 1 to 5 that have been executed on Machine A.
additionally on machine B execute:
**6. Insert Remote LCM record in Mongo DB**:  
db.remote_lcm.insert({"domain" : "0.0.0.0", "protocol" : "https", "port" :"4444"})
Do not forget to replace the value of "domain" with the IP/host of the source lcm.

**7. make POST request**  to url as bellow:

https://{destination_lcm_host}:4444/client/v0/remote/{remote_lcm_id}/metadata/{metadata_id}
and body : {"local-storage-id" : "{local-storage-id}"}
Where {remote_lcm_host} is the public address of Machine A.
{remote_lcm_id} is the ID of the mongo record inserted on step # 6
{local-storage-id} is the id of the storage inserted on step 5 for machine B.
{metadata_id} is id of the mongo record inserted on step # 6 for **machine A**
{destination_lcm_host} is the IP(or address) of the destination machine B.

sample request:

https://0.0.0.0:4444/client/v0/remote/585017ae62acc65f17dff7d2/metadata/585a57136d31212d0ad4fcc6

body:

{
"local-storage-id" : "585011ce8fa6e3eb520f9b08"
}
  

