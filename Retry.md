In ui tests, a lot can fail. Some things even only sometimes. So a retry mechanism is crucial for certain actions.
Before v2.0.0, some Find methods automatically did some retrying, this is now removed and it is up to the developer to decide, where retries should be used.

To make retrying easier, there is the static `Retry` class which provides help with retrying.

Most of the methods provide all or some of following parameters:

| Name | Description |
| --- | --- | --- |
| retryMethod | aaa |
| checkMethod| aaa |
