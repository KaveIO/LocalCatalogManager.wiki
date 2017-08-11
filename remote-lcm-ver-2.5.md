```javascript

{  
   "name":"R-LCM https",
   "domain":"10.191.30.200",
   "protocol":"https",
   "port":4444,
   "status":"INACCESSIBLE : java.net.ConnectException: Connection refused (Connection refused)"
}
```

**name** :  meaningful human readable name.  

**domain** :  domain/ip where the LCM is hosted.

**protocol** : http or https 

**port**: the port on which is setup LCM

**status**: message contains the last accessibility status . Possible statused: INACCESSIBLE  + error message or ACCESSIBLE  in case the remote LCM was accessible during the last test