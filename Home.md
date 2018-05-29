# Reactive implementation of the InfluxDB client

The reactive implementation should be solution for:
- Inconsistency in API
- Asynchronous API
- Performance improvement 

There are several [implementations](http://www.reactive-streams.org/announce-1.0.0#implementations) of the [Reactive Streams](http://www.reactive-streams.org): RxJava, Reactor, Vert.x... 

The [Reactor](https://projectreactor.io) was adopted into Spring 5.0 and it is foundation for the reactive modules in Spring:
- Spring WebFlux - [Reactive REST](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/reactive/function/client/WebClient.html)
- Spring Data - [Reactive data access](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/reactive/ReactiveCrudRepository.html)
   - [Reactive Couchbase](https://github.com/spring-projects/spring-data-couchbase/blob/master/src/main/java/org/springframework/data/couchbase/repository/support/SimpleReactiveCouchbaseRepository.java)
   - [Reactive Mongo](https://github.com/spring-projects/spring-data-mongodb/blob/master/spring-data-mongodb/src/main/java/org/springframework/data/mongodb/repository/support/SimpleReactiveMongoRepository.java)
   - [Reactice Cassandra](https://github.com/spring-projects/spring-data-cassandra/blob/master/spring-data-cassandra/src/main/java/org/springframework/data/cassandra/repository/support/SimpleReactiveCassandraRepository.java)

### Pros
- [Modern & Hype](https://trends.google.com/trends/explore?date=all&q=reactive%20java)
- Performance
- Asynchronous
- Built in back pressure

### Cons
- The reactive implementation needs a large library (Reactor - [1.3MB](https://mvnrepository.com/artifact/io.projectreactor/reactor-core/3.1.7.RELEASE)) => split java client into multimodule project ([Maven BOM pattern](https://howtodoinjava.com/maven/maven-bom-bill-of-materials-dependency/))