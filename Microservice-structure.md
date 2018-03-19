In this page we introduce the microservice structure. This includes the folder, package and class structure.

## Project structure ##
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
        |                   -- MyMsApplication.java
        |                   -- MyMsController.java
        |                   -- IMyMsService.java
        |                   -- MyMsService.java
        |-- resources
        |   -- application.yml
    |-- test
        |-- java
        |   `-- org
        |       `-- dice_research
        |           `-- sask
        |               `-- my_ms
```
## MsApplication class ##

The following code shows the code with the annotaions to start a microservice as Eureka client.

```
@SpringBootApplication
@EnableDiscoveryClient
public class DiscoveryClientApplication {
	public static void main(String[] args) {
		SpringApplication.run(DiscoveryClientApplication.class, args);
	}
}
```