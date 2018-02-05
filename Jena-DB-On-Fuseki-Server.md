#### Download image, start and run docker container with the right port. To store fuseki data in a specified location on the host (e.g. for disk space), specify it using -v :
```
docker run -d --name fuseki -p 3030:3030 -v /c/data/fuseki:/fuseki stain/jena-fuseki
```

#### browse to [localhost:3030](http://localhost:3030) then create a persistent dataset and name it "sask".

##### Username: Admin 
##### Password :
```
docker logs fuseki 
```



