In this page we introduce the microservice structure. This includes the folder, package and class structure.

Our microservices are maven projects with the following structure:

```
my-ms
|-- .gitignore
|-- pom.xml
`-- src
    |-- main
       |-- java
       |   `-- org
       |       `-- dice_research
       |           `-- sask
       |               `-- my_ms
       |                   `-- MyMsApplication.java
       |                       `-- MyMsController.java
       |                           `-- IMyMsService.java
       |                               `-- MyMsService.java
       |-- resources
       |   `-- application.yml
    |-- test
       |-- java
       |   `-- org
       |       `-- dice_research
       |           `-- sask
       |               `-- my_ms
       |                   `-- test 
```
 