## Download and install
Download image, start and run docker Elasticsearch Kibana and Logstash containers with the specific ports. The order of running them is important :
```
### Elasticsearch
```
docker run --name kibana --link elasticsearch:elasticsearch -p 5601:5601 -d docker.elastic.co/kibana/kibana:6.0.1
```

### Kibana
```
docker run -d --name elasticsearch  -p 9200:9200 -p 9300:9300 -v C:/esdata:/usr/share/elasticsearch/data docker.elastic.co/elasticsearch/elasticsearch:6.0.1

### Logstash
```
docker run -h docker.elastic.co/logstash/logstash:6.0.1 --name logstash --link elasticsearch:elasticsearch -it --rm -v C:/usr/share/logstash/pipeline/:/usr/share/logstash/pipeline/ docker.elastic.co/logstash/logstash:6.0.1 -f /usr/share/logstash/pipeline/logstash.conf
```
### Logstash configuration file
```
Create logstass.conf file with the following content then store it in: C:/usr/share/logstash/pipeline/

input {
       stdin {}
}
 
output { 
         elasticsearch {hosts => [ "elasticsearch:9200" ]}
}



