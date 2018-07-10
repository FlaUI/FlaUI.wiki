In ui tests, a lot can fail. Some things even only sometimes. So a retry mechanism is crucial for certain actions. \
Before v2.0.0, some Find methods automatically did some retrying, this is now removed and it is up to the developer to decide, where retries should be used.

To make retrying easier, there is the static `Retry` class which provides help with retrying.

## Parameters
Most of the methods provide all or some of following parameters:

| Name | Description |
| --- | --- |
| retryMethod | The method that is run in the retry. |
| checkMethod | A method that is used to decide if a retry is/isn't needed, can be based on the result of `retryMethod`. |
| timeout | A `TimeSpan` defining how long it should retry until it times out. |
| interval | A `TimeSpan` defining how long the interval between retries is. |
| throwOnTimeout | A flag defining if the retry should throw a `TimeoutException` when it didn't complele within the given `timeout` or just should return a default value. |
| ignoreException | A flag defining if the retry should continue if the `retryMethod` or `checkMethod` ends in an exception or if it should abort and just throw it. |

## Methods
The following methods are available:
####  Retry.While
This is the generic version (that is actually used by all others as well).
This method allow you to define everything on your own.
####  Retry.WhileTrue
This method retries while the given method returns `true`.
####  Retry.WhileFalse
This method retries while the given method returns `false`.
####  Retry.WhileNull
This method retries while the given method returns `null`.
####  Retry.WhileEmpty
This method retries while the given method returns `null` or en empty `IEnumerable`.
####  Retry.WhileException
This method retries while the given method has an exception.
There are two variants of it: one which returns succcess / fail and the other which returns the return value of the `retryMethod`.

## RetryResult
The result of the `Retry` methods is a `RetryResult` (starting from 2.0.0-rc1). \
The `RetryResult` object contains various information about the retry and its result. \
It contains field with information about the run-time, duration, number of iterations but also fields about the last exception that occured in the retry and finally also the result of the retry method. Check out the class for more descriptions.

## Examples
```csharp
Retry.WhileNull(() => window.FindFirstChild(
    cf => cf.ByAutomationId("textboxName")),
    throwOnTimeout: false, ignoreException: true);
```