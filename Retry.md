In ui tests, a lot can fail. Some things even only sometimes. So a retry mechanism is crucial for certain actions. \
Before v2.0.0, some Find methods automatically did some retrying, this is now removed and it is up to the developer to decide, where retries should be used.

To make retrying easier, there is the static `Retry` class which provides help with retrying.

Most of the methods provide all or some of following parameters:

| Name | Description |
| --- | --- |
| retryMethod | The method that is run in the retry. |
| checkMethod | A method that is used to decide if a retry is/isn't needed, can be based on the result of `retryMethod`. |
| timeout | A `TimeSpan` defining how long it should retry until it times out. |
| interval | A `TimeSpan` defining how long the interval between retries is. |
| throwOnTimeout | A flag defining if the retry should throw a `TimeoutException` when it didn't complele within the given `timeout` or just should return a default value. |
| ignoreException | A flag defining if the retry should continue if the `retryMethod` or `checkMethod` ends in an exception or if it should abort and just throw it. |

The following methods are available:
####  Retry.While
####  Retry.While
####  Retry.While
####  Retry.While
####  Retry.While
