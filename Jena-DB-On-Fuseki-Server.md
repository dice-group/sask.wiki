## Download and install
Download image, start and run docker container with the right port. To store fuseki data in a specified location on the host (e.g. for disk space), specify it using -v :
```
docker run -d --name fuseki -p 3030:3030 -v /c/data/fuseki:/fuseki stain/jena-fuseki:3.6.0
```

## Access Fuseki
Browse to [localhost:3030](http://localhost:3030) the credentials are are **admin** and the password you will find the the logs.
```
docker logs fuseki 
```
Login and then create a persistent dataset, name it "sask" and select "Persistent"

## Rdf formats supported by Jena
•	Turtle
•	N-Triples
•	NQuads
•	TriG
•	JSON-LD
•	RDF/XML
•	RDF/JSON
•	TriX
•	RDF Binary



