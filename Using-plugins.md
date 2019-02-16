Transformer's conversion between HAR and locustfile is very **simple**: at its core, it just executes each HTTP call from the HAR file with [requests][] in the [`@task`][task-decorator] methods and [TaskSet][] definitions Locust expects.

[requests]: http://docs.python-requests.org/en/master/
[task-decorator]: https://docs.locust.io/en/stable/api.html#task-decorator
[TaskSet]: https://docs.locust.io/en/stable/api.html#taskset-class

**Anything more complex** has to happen via the **plugin system.**
Thanks to this separation, we keep Transformer's core small and generic, and users easily add the features they need without having to fork Transformer or learn about its internals.

