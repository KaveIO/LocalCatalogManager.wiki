# Requirements
The LocalCatalogManager is build as a complete stand-alone application. You'll need java 8 or higher to be able to run it. 

# Getting the software

You can download the latest binaries from the official [release page](https://github.com/KaveIO/LocalCatalogManager/releases).

# Installation
Since version 0.2 the LCM is packaged in a zip file or a tarball. Download your preferred version and unpack it. 

**Example** 
```
   wget http://repos:kaverepos@repos.dna.kpmglab.com/noarch/LocalCatalogManager/0.1.2-Beta/LocalCatalogManager-0.1.2-SNAPSHOT-bin.zip
   unzip LocalCatalogManager-0.1.2-SNAPSHOT-bin.zip
```

# Configuration
Since version  0.2.3 the configuration can be done through the **config/application.properties**  and  **config/security.properties** files. It is supposed that application.properties could be exchanged between separate LCM instances but security.properties file MUST be secured and kept privately. For older version(0.2.2 and bellow)all the properties are in **config/application.properties**.

application.properties file: 

| property                     | default    | description | 
| ---------------------------- | ---------- | ----------- | 
| lcm.server.name              | localhost  | The name of the server. All redirecting links a based on this name.|  
| lcm.server.port              | 8081       | The port the server will bind on |  
| lcm.server.securePort        | 4444       | The secure port the server will bind on |
| lcm.server.storage           | mongo      | The storage engine for the metadata. Currently 'file' and 'mongo' are supported |   
| lcm.server.storage.file.path | data       | The path on which the metadata is stored if the storage engine is set to: file. This is relative from the root of the application folder however absolute paths are accepted as well. It is advisable to place this outside of the application folder. This will allow for upgrading of the application without losing metadata. |   
|lcm.server.storage.mongo.host  |localhost  | MongoDB setting. Used only when lcm.server.storage is set to 'mongo'|  
|lcm.server.storage.mongo.port  |27017      | MongoDB setting. Used only when lcm.server.storage is set to 'mongo'|  
|lcm.server.storage.mongo.database  |lcm      | MongoDB setting. Used only when lcm.server.storage is set to 'mongo'. Use 'lcm' if you don't have any |  
|lcm.server.storage.mongo.username  |        | MongoDB setting. Used only when lcm.server.storage is set to 'mongo'|  
|lcm.server.storage.mongo.password  |        | MongoDB setting. Used only when lcm.server.storage is set to 'mongo'|  
|lcm.server.basic.authentication.enabled |true   | allow to use basic authentication |
|lcm.server.session.authentication.enabled |true    |allow to use session authentication|
|lcm.client.name |localhost |    |
|lcm.client.port |8080   | The port the server will bind on |
|lcm.client.securePort |4442        | The secure port the server will bind on  |

security.properties

| property                     | description | 
| ---------------------------- | ----------- | 
|lcm.server.security.encryption.key| used to encrypt/decrypt LCM secret data like passwords. It must be 16 symbols long |
|lcm.server.adminUser| username of master admin account| 
|lcm.server.adminPassword=admin|password of master admin account. In future this field will be removed in security reasons| 
|lcm.server.security.keystore| path to the key store file i.e certificates/lcm-keystore.jks|
|lcm.server.security.keystoreType| keystore type : JKS|
|lcm.server.security.keystorePassword| keystore password |
|lcm.server.security.keystoreAlias| |
|lcm.server.security.keystoreKeypass| |
|lcm.server.security.truststore|path to the trust store file i.e certificates/lcm-truststore.jks|
|lcm.server.security.truststorePassword| |
|lcm.server.security.truststoreType|truststore type JKS|
|lcm.server.unsafe | Default false,  Disable server module SSL|
|lcm.client.security.keystore| path to the key store file i.e certificates/ui-keystore.jks|
|lcm.client.security.keystoreType| keystore type : JKS|
|lcm.client.security.keystorePassword| keystore password |
|lcm.client.security.keystoreAlias| |
|lcm.client.security.keystoreKeypass| |
|lcm.client.security.truststore|path to the trust store file i.e certificates/ui-truststore.jks|
|lcm.client.security.truststorePassword| |
|lcm.client.security.truststoreType|truststore type JKS|
|lcm.client.unsafe | Default false, Disable client module SSL |

Most of the above properties are generated during the ssl generation. [This article](Generate-SSL-security-files) explains how to generate SSL security files if this is needed.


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

# Running
This application is a complete stand-alone application it doesn't require a application container. You should run it with the following command. 

Run LCM  Server with
```
   $ bin/start-server.sh
```

Run LCM  UI with
```
   $ bin/start-ui.sh
```

# Accessing

Depending on the settings that you have entered in previous step LCM ui will be available
on :
1. In case of secure login(lcm.client.unsafe=true)   
https://<lcm.client.name>:<lcm.client.securePort>/
2. In case of non secure login (lcm.client.unsafe=false)  
http://<lcm.client.name>:<lcm.client.port>/






