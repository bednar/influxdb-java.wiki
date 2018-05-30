# Reactive implementation of the InfluxDB client

The reactive implementation should be solution for:
- Inconsistency in API
- Asynchronous API
- Performance improvement 

There are several [implementations](http://www.reactive-streams.org/announce-1.0.0#implementations) of the [Reactive Streams](http://www.reactive-streams.org): RxJava, Reactor, Vert.x... 

The [Reactor](https://projectreactor.io) was adopted into Spring 5.0 and it is foundation for the reactive modules in Spring, so reactive programming comes to the Spring:
- Spring WebFlux - [Reactive REST](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/reactive/function/client/WebClient.html)
- Spring Data - [Reactive data access](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/reactive/ReactiveCrudRepository.html)
   - [Reactive Couchbase](https://github.com/spring-projects/spring-data-couchbase/blob/master/src/main/java/org/springframework/data/couchbase/repository/support/SimpleReactiveCouchbaseRepository.java)
   - [Reactive Mongo](https://github.com/spring-projects/spring-data-mongodb/blob/master/spring-data-mongodb/src/main/java/org/springframework/data/mongodb/repository/support/SimpleReactiveMongoRepository.java)
   - [Reactive Cassandra](https://github.com/spring-projects/spring-data-cassandra/blob/master/spring-data-cassandra/src/main/java/org/springframework/data/cassandra/repository/support/SimpleReactiveCassandraRepository.java)

We can use the [Retrofit RxJava adapter](https://github.com/square/retrofit/tree/master/retrofit-adapters/rxjava2).

### Pros
- [Modern & Hype](https://trends.google.com/trends/explore?date=all&q=reactive%20java)
- Performance
- Asynchronous
- Built in back pressure

### Cons
- The reactive implementation needs a large library (RxJava - [2.2MB](https://mvnrepository.com/artifact/io.reactivex.rxjava2/rxjava/2.1.14)) => split java client into multimodule project ([Maven BOM pattern](https://howtodoinjava.com/maven/maven-bom-bill-of-materials-dependency/))

### InfluxDBReactive
```
package org.influxdb;

import javax.annotation.Nonnull;

import io.reactivex.Flowable;
import io.reactivex.Maybe;
import org.influxdb.dto.Point;
import org.reactivestreams.Publisher;

/**
 * @author Jakub Bednar (bednar@github) (29/05/2018 14:58)
 */
public interface InfluxDBReactive
{
	/**
	 * Write a single Point to the default database.
	 *
	 * @param point The point to write
	 *
	 * @return {@link Maybe} emitting the saved entity.
	 */
	Maybe<Point> write(@Nonnull Point point);

	/**
	 * Write a bag of Points to the default database.
	 *
	 * @param points The points to write
	 *
	 * @return {@link Flowable} emitting the saved entities.
	 */
	Flowable<Point> writeAll(@Nonnull Iterable<Point> points);

	/**
	 * Write a stream of Points to the default database.
	 *
	 * @param pointStream The stream of points to write
	 *
	 * @return {@link Flowable} emitting the saved entities.
	 */
	Flowable<Point> writeAll(@Nonnull Publisher<Point> pointStream);

	/**
	 * Write a single Measurement to the default database.
	 *
	 * @param measurement The measurement to write
	 * @param <M>         The type of the measurement - POJO
	 *
	 * @return {@link Maybe} emitting the saved entity.
	 */
	<M> Maybe<M> writeMeasurement(@Nonnull M measurement);

	/**
	 * Write a bag of Measurements to the default database.
	 *
	 * @param measurements The measurements to write
	 * @param <M>          The type of the measurement - POJO
	 *
	 * @return {@link Flowable} emitting the saved entities.
	 */
	<M> Flowable<M> writeAllMeasurements(@Nonnull Iterable<M> measurements);

	/**
	 * Write a stream of Measurements to the default database.
	 *
	 * @param pointStream The stream of measurements to write
	 * @param <M>         The type of the measurement - POJO
	 *
	 * @return {@link Flowable} emitting the saved entities.
	 */
	<M> Flowable<M> writeAllMeasurements(@Nonnull Publisher<M> pointStream);
}
```