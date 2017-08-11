## Overview

This document  explains how to trigger data transfer.

## Prerequisites
It is supposed that LCM is installed and configured on the destination and source machines.How to install LCM?
[Follow this instructions](Installation&-configuration)


## How to transfer data 
### On the source LCM
**1. Create a storage if it does not exists. How to create a storage? Follow bellow instructions**  
1. Login in LCM UI.  
2. Go  to 'Administration' - > 'Storage' tab -> Click on 'Create' button.  
3. Fill  the form as [storage description](storage-description-ver-2.5).

**2. Create a metadata if it does not exists. How to create a metadata? Follow instructions below**  
1. Login in LCM UI.  
2. Go  to 'Metadata' -> Click on 'Create' button.  
3. Write the metadata according to [metadata description](metadata-description-ver-2.5). Since 0.2.4 the metadata form is divided by sections.

**3. Wait until the metadata is enriched(there should be force enrichment button in future).**  
For newly created metadata If 'dynamic.data' exists you can determinate that the metadata is enriched. 

### On the destination LCM

**1. Create a storage if it does not exists. How to create a storage? Follow instructions below.**  
1. Login in LCM UI.  
2. Go  to 'Administration' - > 'Storage' tab -> Click on 'Create' button.  
3. Fill  the form as [storage description](storage-description-ver-2.5).

**2. Create remote LCM if it does not exists. How to create a Set up remote LCM Data? Follow instructions below**  
1. Login in LCM UI.  
2. Go  to 'Administration' - > 'Remote LCM' tab -> Click on 'Create' button.  
3. Fill all the fields. Check [Remote LCM object description](remote-lcm-ver-2.5). You can get the values from the application.properties file of the remote LCM. Make sure that the  ports are open on the remote machine! Check the firewall and add the ports if needed.


**3. Trigger transfer.**  
1. Login in the destination LCM UI.  
2. Go to 'Transfer' tab  ->  select 'schedule' sub-tab.
3. Search for metadata in the created remote LCM on step #2 in the source LCM
4. Click on on transfer button for selected metadata.
5. Fill the popped up window and click start. There are a few notes that you need keep in mind
    * possible data transformations. Only structured data to structured data is possible to be transferred or File to File. 
File types: file, s3file, hdfsfile
Structured data types: hive,  json,  mongo, csv etc.
Note:  you can describe csv and json files in two ways -  like file or like data.  When csv file is described like "file"(s3file hdfsfile)  then its content is not pares and it is transfferd  like byte stream. That means that transfer is much faster but transformation is not possible.
    * how metadata namespaces work. The namespace is a sequence of identifiers separated by slashes i.e 'kpmg/lcm/test1'. Identifiers are described by letters, numbers, dash('-') and  '_'.
    *  "transformations settings" exists, check it carefully. 
6. Click start 

**4. Monitor transfer.**  
Once the transfer is triggered you would like to know what is the progress is

1. Login in LCM UI.  
2. Go to 'Transfer' tab  ->  select 'Monitor' sub-tab.

In case of  FAILURE status you may need to check the logs where you can find detailed information.
