## Running
This application is a complete stand-alone application it doesn't require a application container. You should run it with the following command. 

```
   $ bin/start-server.sh
```

This will start the LCM. Keep in mind the UI isn't implemented yet. If you want to use it. You'll have to make some curl calls. (or wrap them in a nice script)

## Python Sample Client

```python
import urllib2
import pprint
import json

class LCMConnector(object):

  _url = None
  _user = None
  _token = None

  def __init__(self, url):
    self._url = url

  def authenticate(self, username, password):
    url = '%s/client/login' % (self._url)

    req = urllib2.Request(url, "{\"username\": \"%s\", \"password\": \"%s\"}" % (username, password), headers={
      "Content-Type": "application/nl.kpmg.lcm.server.rest.client.types.LoginRequest+json"})
    f = urllib2.urlopen(req)

    if f.code != 200:
      raise Exception("Could not authenticate")

    self._user = username
    self._token = f.read()

  def request(self, path, parse_output=True, data=None, headers={}, **kwargs):
    if self._user is None:
      raise Exception("No authentication user found")
    if self._token is None:
      raise Exception("No authentication token found")

    url = '%s/%s' % (self._url, path)
    headers['LCM-Authentication-User'] = self._user
    headers['LCM-Authentication-Token'] = self._token

    req = urllib2.Request(url, data, headers, **kwargs)
    f = urllib2.urlopen(req)

    if parse_output:
      return json.loads(f.read())
    else:
      return f

connector = LCMConnector("http://localhost:8080")
connector.authenticate("admin", "admin") 

print ""
print "List all the metadata"
pprint.pprint(connector.request("client/v0/local/"))


print ""
print "Show a single piece of metadata"
pprint.pprint(connector.request("client/v0/local/wifiMeasurement"))
    
print ""
print "Insert a piece of metadata"
connector.request(
  "client/v0/local/", 
  False,  
  json.dumps({
    "name": "wifiMeasurement",
    "data": {"uri": "hdfs://la/my/file/path"},
    "general": {"tags": ["la"]},
    "schema": {
      "type": "avro",
      "content": {
        "namespace": "tst_la",
        "type": "record",
        "name": "wifiMeasurement_v2",
        "fields": [
          {"name": "measurementTimestamp", "type": "long"},
          {"name": "processingTimestamp", "type": "long"},
          {"name": "application", "type": "string"},
          {"name": "value", "type": "record", "fields": [
            {"name": "typenr", "type": "int"},
            {"name": "seqnr", "type": "int"},
            {"name": "droneid", "type": "string"},
            {"name": "sourcemac", "type": "string"},
            {"name": "signal", "type": "int"},
            {"name": "subtypenr", "type": "int"},
            {"name": "retryflag", "type": "int"}
          ]},
          {"name": "history", "type": "array", "items": "string"}
        ]
      }
    }
  }), {"Content-Type": "application/nl.kpmg.lcm.server.data.MetaData+json"})
```

## Rest Interface 
 * (maarten) At time of writing I'm heavily influenced by this article http://www.infoq.com/articles/subbu-allamaraju-rest. This makes a case about documentation and structuring of a REST interface which looks amazing. However I'm struggling with its practicality so can't go full out on this. So at least here a description of what is currently supported. 

### Downloading and transferring data through the REST interface
Currently the client can download and transfer the data (raw data) through the rest interface.  An example of a download request is:
```
  {
   "operation" : "Download",
   "parameters" : {
     "type" : "csv"
    }
  }
```
The type is the file type (in the above example csv).  This request operation will return a file with name in the format: *'metaDataName'_'metaDataVersionNumber'.'type'*.  To transfer the data file the user would give the word 'copy' for operation,  as an example:
```
{
  "operation" : "copy",
  "parameters" : {
    "type" : "csv",
    "storagePath" : "/tmp",
    "Path" : "randB"
  }
 }
``` 
The destination file has the form *'storagePath'/'Path'.'type'*.  When the raw data is copied from one location to another we want to keep track of the various duplicate raw data locations.  The details of the method for keeping track of multiple data locations is explained [here](DuplicateDataLocations).
### Get the interface description
http://localhost:8080/application.wadl

### Client v0 local 
This interface deals with Handling local metadata. In this case local metadata means the data local to the LocalCatalogManager in contrast to metadata on a different (remote) LocalCatalogManager.

#### GET http://localhost:8080/client/v0/local
Returns the names of all MetaData sets and a link to their head revision.

**example response**
```
{
  "items": [
    {
      "item": {
        "name": "example",
        "data": {
          "uri": "file://local/user/bob/train_schedule"
        },
        "origin": {
          "created": "LOCAL",
          "dependencies": {
            "lcm://lcm.kave.io/bob/list_of_trains": {
              "version": "v1"
            },
            "lcm://lcm.kave.io/bob/railway_graph": {
              "version": "v1"
            },
            "hdfs://namenode/user/bob/test_data": {
              "updated-timestamp": 132464684
            },
            "file:///data/share/some-file": {
              "updated-timestamp": 132464684
            }
          },
          "creation": {
            "method": "hive",
            "content": "create table train_schedule as select * from list of graphs"
          }
        },
        "general": {
          "creation_date": "01-01-2015 00:00:00",
          "owner": "bob",
          "description": "This is the newly computed train schedule for optimized transport flow.",
          "tags": [
            "train",
            "svm",
            "lolwut"
          ],
          "size": 351684984631,
          "records": 3455461
        },
        "version": {
          "number": "1"
        }
      },
      "links": [
        {
          "rel": "self",
          "href": "http://localhost:8080/client/v0/local/example/1"
        },
        {
          "rel": "local.metadata.all_versions",
          "href": "http://localhost:8080/client/v0/local/example"
        }
      ]
    }
  ],
  "links": [
    {
      "rel": "local.metadata.overview",
      "href": "http://localhost:8080/client/v0/local"
    },
    {
      "rel": "local.metadata.create",
      "href": "http://localhost:8080/client/v0/local",
      "type": "application/nl.kpmg.lcm.server.data.MetaData+json"
    }
  ]
}
```

#### GET http://localhost:8080/client/v0/local/{name}
Returns the head revision of MetaData with name: {name}

**example response**
```
{
  "item": {
    "name": "example",
    "data": {
      "uri": "file://local/user/bob/train_schedule"
    },
    "origin": {
      "created": "LOCAL",
      "dependencies": {
        "lcm://lcm.kave.io/bob/list_of_trains": {
          "version": "v1"
        },
        "lcm://lcm.kave.io/bob/railway_graph": {
          "version": "v1"
        },
        "hdfs://namenode/user/bob/test_data": {
          "updated-timestamp": 132464684
        },
        "file:///data/share/some-file": {
          "updated-timestamp": 132464684
        }
      },
      "creation": {
        "method": "hive",
        "content": "create table train_schedule as select * from list of graphs"
      }
    },
    "general": {
      "creation_date": "01-01-2015 00:00:00",
      "owner": "bob",
      "description": "This is the newly computed train schedule for optimized transport flow.",
      "tags": [
        "train",
        "svm",
        "lolwut"
      ],
      "size": 351684984631,
      "records": 3455461
    },
    "version": {
      "number": "1"
    }
  },
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/client/v0/local/example/1"
    },
    {
      "rel": "local.metadata.all_versions",
      "href": "http://localhost:8080/client/v0/local/example"
    }
  ]
}
```

#### GET http://localhost:8080/client/v0/local/{name}/{version}
Returns the head revision of MetaData with name: {name} and version: {version}

**example response**
```
{
  "item": {
    "name": "example",
    "data": {
      "uri": "file://local/user/bob/train_schedule"
    },
    "origin": {
      "created": "LOCAL",
      "dependencies": {
        "lcm://lcm.kave.io/bob/list_of_trains": {
          "version": "v1"
        },
        "lcm://lcm.kave.io/bob/railway_graph": {
          "version": "v1"
        },
        "hdfs://namenode/user/bob/test_data": {
          "updated-timestamp": 132464684
        },
        "file:///data/share/some-file": {
          "updated-timestamp": 132464684
        }
      },
      "creation": {
        "method": "hive",
        "content": "create table train_schedule as select * from list of graphs"
      }
    },
    "general": {
      "creation_date": "01-01-2015 00:00:00",
      "owner": "bob",
      "description": "This is the newly computed train schedule for optimized transport flow.",
      "tags": [
        "train",
        "svm",
        "lolwut"
      ],
      "size": 351684984631,
      "records": 3455461
    },
    "version": {
      "number": "1"
    }
  },
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/client/v0/local/example/1"
    },
    {
      "rel": "local.metadata.all_versions",
      "href": "http://localhost:8080/client/v0/local/example"
    }
  ]
}
```


#### PUT http://localhost:8080/client/v0/local/
#### Content-Type "application/nl.kpmg.lcm.server.data.MetaData+json"
Creates a MetaData set with given name. If the MetaData set already existed it'll create a new version of it. 

Please note: the fields name and version.number will be ignored. Since the user does not control these. For the rest, everything you'll put in here will be persisted.

*** This command requires its own chapter since its so fundamental ***

**example input**
```
  {
    "name": "my_metadata" ,
    "data":{"uri": "hdfs://namenode1/my/path"}}
```

