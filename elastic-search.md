docker-compose.yml

```
version: '3.7'
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.14.0
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms512m -Xmx512m  # 메모리 설정
    ports:
      - "9200:9200"
      - "9300:9300"

  kibana:
    image: docker.elastic.co/kibana/kibana:7.14.0
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch

  logstash:
    image: docker.elastic.co/logstash/logstash:7.14.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
      - ./mysql-connector-java-8.0.25.jar:/usr/share/logstash/mysql-connector-java.jar
    ports:
      - "5044:5044"
    depends_on:
      - elasticsearch
```

docker-compose down
docker-compose up -d

free -h


/usr/share/elasticsearch/config/elasticsearch.yml
```
xpack.security.enabled: true
discovery.type: single-node
```

docker restart elasticsearch

docker exec -it elasticsearch /usr/share/elasticsearch/bin/elasticsearch-setup-passwords auto

/usr/share/kibana/config/kibana.yml
```
elasticsearch.username: "kibana_system"
elasticsearch.password: "생성된_kibana_system_비밀번호"
```

docker restart kibana