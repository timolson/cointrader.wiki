### Esper
Esper is a Complex Event Processing system which allows you to write SQL-like statements that can select time series.  For example:
`select avg(priceAsDouble) from Trade.win:time(30 sec)`
gives the average price over all `Trade`s occuring within the last 30 seconds.

[Esper Tutorial](http://esper.codehaus.org/tutorials/tutorial/tutorial.html) 

[Esper Reference](http://esper.codehaus.org/esper-4.11.0/doc/reference/en-US/html/index.html)

[EPL Language Introduction](http://esper.codehaus.org/esper-4.11.0/doc/reference/en-US/html/epl_clauses.html#epl-intro)

Coin Trader relies heavily on Esper as the hub of the architecture.  The `Context` class manages Esper Engine configuration and supports module loading.

WARNING: any object which has been published to Esper MUST NOT BE CHANGED after being published.  All events are "in the past" and should not be touched after creation. For example, if a business object changes state, publish a state-change notification rather than publishing the mutable business object.


### Guice
The [[Context|The-Context-Class]] manages dependency injection with a wrapped implementation of [Guice](https://code.google.com/p/google-guice/) along with the [JSR-330](https://code.google.com/p/google-guice/wiki/JSR330) annotations `@Inject` and `@Singleton`.  Simply use the `@Inject` annotation on fields and constructors, then `attach()` your class to the `Context`.  The `Context` will use its Guice injector to instantiate your attached class and populate the `@Inject`ed fields with other attached members of the Context.

Guice powers the dependency injection performed by the Context, but Coin Trader mostly abuses the Guice model.  The Guice Injector is wrapped by `org.cryptocoinpartners.util.Injector`, but in Coin Trader, the `Context` is really the main actor.  The `Context` acts like a dependency scope and manages the underlying injections dynamically, so you don't have to worry much about Guice.  In your module classes, you might want to access the Injector like this:

```
@Inject org.cryptocoinpartners.util.Injector injector;
private void myFoo() {
  MyClass instance = injector.getInstance(MyClass.class);
}
```

Any module classes attached to a `Context` have bindings created for them (see [Services](#services)) so that subsequently attached classes may access that module by injection.

### Configuration
We use [Apache Commons Configuration](http://commons.apache.org/proper/commons-configuration/) to load system properties, `cointrader.properties`, and module’s `config.properties` files.

### Logging
We log using the slf4j api.  For any class attached to a Context or otherwise instantiated by injection, you can use this pattern:

```java
@Inject private Logger log;
private void doLog() { log.debug("log is not null because it was injected by the Context."); }
```

Otherwise the standard SLF4J idiom looks like this:
```java
Logger log = LoggerFactory.getLogger(MyClass.class);
log.debug("it works");
```

The underlying log implementation is logback, and the config file is at `src/main/resources/logback.xml`


#### Log Levels
* `trace`: spammy debug
* `debug`: regular debug
* `info`: for notable infrequent events like connected to DB or data source
* `warn`: problems which can be recovered from.  notify human administrator
* `error`: problems which have no recovery.  notify human administrator immediately

### Joda Time
The date and time classes of [JodaTime](http://www.joda.org/joda-time/) are the basis for a new standard in Java.  Coin Trader primarily uses `Instant`s to record event times at millisecond resolution locally, but second resolution from most of the markets.