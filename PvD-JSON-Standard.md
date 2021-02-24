# Unfinished

Data will be sent between the backend and frontend in JSON format.

## For DB Info
The client will send the server a GET request to an endpoint, maybe:
```
http://website.com/get/db
```
The server should return a list of databases in the format:
```
{
  dbs: ["db1", "db2", "db3"]
}
```

## Attributes
After the user selects a 

## To receive, process, and return data
When the user submits data, the client will send the data in the body of a POST request. The endpoint could be:
```
http://website.com/post/process
```
The POST body will have data in the form of:
```
{
  time: <int>,
  proxAttrs: [
    {
      name: 
    }
  ]
}
```