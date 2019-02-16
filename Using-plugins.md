Transformer's conversion between HAR and locustfile is very **simple**: at its core, it just executes each HTTP call from the HAR file with [requests][] in the [`@task`][task-decorator] methods and [TaskSet][] definitions Locust expects.

[requests]: http://docs.python-requests.org/en/master/
[task-decorator]: https://docs.locust.io/en/stable/api.html#task-decorator
[TaskSet]: https://docs.locust.io/en/stable/api.html#taskset-class

**Anything more complex** has to happen via the **plugin system.**
Thanks to this separation, we keep Transformer's core small and generic, and users easily add the features they need without having to fork Transformer and learn about its internals.

<!-- toc -->

- [Where to find plugins](#where-to-find-plugins)
- [How to use a specific plugin](#how-to-use-a-specific-plugin)
  * [Command-line](#command-line)
  * [Library](#library)
- [Plugin examples](#plugin-examples)

<!-- tocstop -->

# Where to find plugins

Plugins come from different sources:
  - Some of them are shipped with Transformer itself: for instance, [_Sanitize Headers_][sanitize_headers] is so useful that it is enabled by default.
  - Others can be distributed on PyPI: since plugins are regular Python modules, they can be reused like any library.
  - What is still missing can simply be implemented by you. The [_Writing plugins_](Writing-plugins) section explains how to do this.

[sanitize_headers]: https://github.com/zalando-incubator/Transformer/blob/master/transformer/plugins/sanitize_headers.md

# How to use a specific plugin

**Plugins are normal Python modules**, so they have an **identifier**.
For instance, the [_Sanitize Headers_][sanitize_headers] is identified by `transformer.plugins.sanitize_headers`, which is the name of [its module](https://github.com/zalando-incubator/Transformer/blob/master/transformer/plugins/sanitize_headers.py).
(You would usually not explicitly enable _Sanitize Headers_, since it is enabled by default, but it serves as an example here.)

When you know the name of a plugin, you can tell Transformer to use it either with the `transformer` command-line tool, or with functions of the Transformer library.

## Command-line

Use the `-p`/`--plugin` option with the plugin identifier:

```bash
$ transformer -p transformer.plugins.sanitize_headers ...
```

Specify that option multiple times (with appropriate plugin identifiers) to enable the corresponding plugins.

## Library

Use the `dump` or `dumps` method and provide the names of the plugins you want to use to the `plugins` argument:

```py
from sys import stdout
import transformer

scenarios = [...]
transformer.dump(
    stdout,
    scenarios,
    plugins=["transformer.plugins.sanitize_headers"]
)
```

# Plugin examples

Shipping with Transformer (under `transformer.plugin.*`):
  - [_Sanitize Headers_][sanitize_headers]: Remove Chrome-specific pseudo-headers not actually exchanged with the target, but added to the HAR file by the recording tool.

Implemented for our needs at Zalando:
  - Convert a specific incoming cookie into a header sent with each outgoing request.
  - Emit [OpenTracing spans](https://opentracing.io/docs/overview/spans/) in all outgoing requests.
  - Extract an ID from some real incoming response and insert it at a placeholder in a subsequent outgoing request.