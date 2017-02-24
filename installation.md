# Requirements
The LocalCatalogManager is build as a complete stand-alone application. You'll need java 8 to be able to run it. 

# Getting the software
You can download our builds at the following locations. 

- 0.2.2 [tar.gz](https://github.com/KaveIO/LocalCatalogManager/releases/download/v0.2.2-beta/lcm-complete-0.2.2-SNAPSHOT-bin.tar.gz)
- 0.2.0 [tar.gz](https://github.com/KaveIO/LocalCatalogManager/releases/download/v0.2.0-beta/lcm-complete-0.2.0-bin.tar.gz)

# Installation
Since version 0.2 the LCM is packaged in as a tarball. Download your preferred version and unpack it. 

**Example** 
```
   wget https://github.com/KaveIO/LocalCatalogManager/releases/download/v0.2.0-beta/lcm-complete-0.2.2-bin.tar.gz
   tar -xvzf lcm-complete-0.2.2-bin.tar.gz
```

# Configuration
Configuration can be done through the **config/application.properties** file. 
 
| property                     | default    | description | 
| ---------------------------- | ---------- | ----------- |
| lcm.server.name              | localhost  | The name of the server. All redirecting links a based on this name. |
| lcm.server.port              | 8080       | The port the server will bind on |


# SSL 
In order to run the LCM you should have a couple certificates. The system is configurable to run without but this is not recommended. Run: 

```bash 
   $ bin/setup-ssl.sh
```

To correctly generate and distribute a couple of self-signed certificates. 

# MongoDB 
The LCM requires a running MongoDB as it's persistent storage. This can be configured via **config/application.properties**. For a testing setup a standard MongoDB Docker can be started via:

```bash 
   $ bin/start-dockerized-mongo.sh
```

DO NOT DO THIS IN PRODUCTION ENVIRONMENTS! 

# Running
This application is a complete stand-alone application it doesn't require a application container. You should run it with the following command. 

```bash
   $ bin/start-server.sh
```
## Notes of version v0.2.0-beta
 - Added LCM to LCM transfer
 - Added two-way SSL
 - Added Hive & CSV support

## Notes of version 0.1.3
 - Implemented the download feature
 - Implemented the copy feature 
 - Added the hive backend

## Notes of version 0.1.2
 - Changed the API to be nicely HATEOAS 
 - Dynamic backend system still largely untested

## Notes of version 0.1

 - The process runs in the frontend. You could nohup the server, however seeing what it does first is advisable. 
 - The path where the metadata is stored is not configurable yet. The current working dir is used. If a folder called "metadata" doesn't exist you'll need to create it yourself.




