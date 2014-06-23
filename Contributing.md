#### Code
The Issues tagged "Want Help" are the easier ones to start with: adding exchanges, listings, and currencies. `Currency`s are easy; we just need to know the symbol and the smallest settlement unit (e.g. satoshis are 1e-8 and pennies are 0.01).  Adding `Market`s is not difficult either; it is mostly just editing a properties file.  See the Wiki for instructions.  Maintaining the `Listing`s available on each `Market` is also easy; just edit the xchangedata.properties file.

More ambitious would be to add a new command or data export function.

If you're into data-visualization, Coin Trader could stream data updates to a JavaScript graphing lib: something like Jetty => JAX-RS => streaming JSON => javascript wouldn't take much to get going in a new server RunMode.


#### Donations
BTC: `1LfA1vKzCuH8ajbTWywTM5R6rjGshimTQr`

All proceeds will be used to support this open-source project.  I would love to use donations to set up data collection servers that provide historical data for the Coin Trader community.
