Data will be sent between the backend and frontend in JSON format.

## For DB Info
The client will send the server a GET request to an endpoint, maybe:
```
http://website.com/get/db
```
The server should return a list of databases in the format:
```
{
  dbs: [<dbName1:string>, <dbName3:string>, <dbName3:string>]
}
```

## Attributes
After the user selects a database, the client will make another GET request to an endpoint, say
```
http://website.com/get/attr/db1
```
The server will respond with JSON with the structure containing all the attributes:
```
{
  attrs: [<attr1:string>, <attr2:string>, <attr3:string>, ...]
}
```

## To receive, process, and return data
When the user submits data, the client will send the data in the body of a POST request. The endpoint could be:
```
http://website.com/post/process
```
The POST body will have data in the form of:
```
{
  db: <string>
  time: <number>,
  cluster: <number>,
  proxAttrs: [
    {
      name: <string>,
      weight: <number>
    },
    {
      name: <string>,
      weight: <number>
    }
  ],
  divAttrs: [
    {
      name: <string>,
      weight: <number>
    },
    {
      name: <string>,
      weight: <number>
    }
  ],
}
```
And the server response will contain data about the clustering algorithm. I'm not sure what information we will get, but to get you started:
```
{
  chartBase64: <str>,
  data: {
    numClusters: <int>,
    avgNodesPerCluster: <int>,
    minNodesPerCluster: <int>,
    maxNodesPerCluster: <int>,
    ...
  }
}
```