Esper is a Complex Event Processing system which allows you to write SQL-like statements that can select time series.  For example:
`select avg(priceAsDouble) from Trade.win:time(30 sec)`
gives the average price over all `Trade`s occuring within the last 30 seconds.

[Esper Tutorial](http://esper.codehaus.org/tutorials/tutorial/tutorial.html) 

[Esper Reference](http://esper.codehaus.org/esper-4.11.0/doc/reference/en-US/html/index.html)

[EPL Language Introduction](http://esper.codehaus.org/esper-4.11.0/doc/reference/en-US/html/epl_clauses.html#epl-intro)

Coin Trader relies heavily on Esper as the hub of the architecture.  The `Context` class manages Esper Engine configuration and supports module loading.

WARNING: any object which has been published to Esper MUST NOT BE CHANGED after being published.  All events are "in the past" and should not be touched after creation. For example, if a business object changes state, publish a state-change notification rather than publishing the mutable business object.
