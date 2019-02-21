If the plugins that come with Transformer (or that you find on PyPI) don't
cover your use-cases, you can implement and use your own plugins.

<!-- toc -->

- [High-level design](#high-level-design)
- [Implementation details](#implementation-details)
- [Name resolution](#name-resolution)

<!-- tocstop -->

### High-level design

Transformer converts data from a HAR file into a locustfile:

![Transformer converts HAR data to a locustfile](https://github.com/zalando-incubator/Transformer/blob/master/images/transformer-design-simple.svg)

Internally, the HAR data is first converted into an intermediate data structure, which is easier to manipulate than JSON (from HAR files) or Python code (of a locustfile).
We can zoom in the "Transformer" part of the diagram to see it (it's the "internal objects" part):

![Transformer's conversion process relies on an intermediate representation composed of "internal objects".](https://github.com/zalando-incubator/Transformer/blob/master/images/transformer-design-internal-objects.svg)

These internal objects belong to one of the following categories:
- **Tasks**: What you put in a simple [Locust TaskSet][taskset]: an atomic action, represented by a simple HTTP request and some pre-/postprocessing code.
- **Scenarios**: How are structured your HAR files with respect to each other, for instance [the per-country, per-segment hierarchy from the _Hierarchical scenarios_ example](Hierarchical-scenarios). A Scenario is a [tree][] containing tasks or more specific scenarios.
- **Python syntax tree**: Towards the end of the Transformer conversion, tasks and scenarios are converted into "abstract" Python code but not yet written in a locustfile. At this stage, any part of the future locustfile can be programmatically modified via the syntax tree. Later, this syntax tree will be converted into concrete Python code written with actual characters.

[taskset]: https://docs.locust.io/en/stable/writing-a-locustfile.html#taskset-class
[tree]: https://en.wikipedia.org/wiki/Tree_(data_structure)

Plugins are pieces of code that modify these internal objects before Transformer converts them into a locustfile:

![Plugins operate on Transformer's internal objects before they are rendered into a locustfile.](https://github.com/zalando-incubator/Transformer/blob/master/images/transformer-design-plugins.svg)

Depending on what a plugin has to do, it will modify a specific subset of these internal objects.
For example, an authentication plugin could target only tasks that make requests to a specific URL.
It would not need to modify scenarios or Python code.

To let Transformer know that this plugin must be executed with task objects passed as input (and not, say, scenario objects), the plugin's author must announce that **the plugin satisfies a specific contract**: the _[OnTask][]_ contract.
[Other contracts](https://github.com/zalando-incubator/Transformer/blob/master/transformer/plugins/contracts.py)
exist for other categories of internal objects, and can be combined for plugins that interact with multiple categories.

[OnTask]: https://github.com/zalando-incubator/Transformer/blob/6519740c10d863cb77689968a2521ac6a153d199/transformer/plugins/contracts.py#L63-L72

### Implementation details

Technically, a Transformer plugin is a **Python function _F_** in a module _M_ and that **announces a contract _C_**.
The "name" of the plugin (as provided to Transformer) is actually the **qualified name of _M_** (see _[Name resolution](#name-resolution)_ below for details).

To announce its contract, the function _F_ is **decorated with `transformer.plugins.plugin`** and the appropriate contract _C_, which is a member of the [`transformer.plugins.Contract`][contract] [enum][]:

[contract]: https://github.com/zalando-incubator/Transformer/blob/6519740c10d863cb77689968a2521ac6a153d199/transformer/plugins/contracts.py#L63
[enum]: https://docs.python.org/3/library/enum.html

```py
from transformer.plugins import plugin, Contract

@plugin(Contract.OnTask)
def my_plugin(t: Task) -> Task:
   ...
```

(Here the contract _C_ is `Contract.OnTask`, which makes the plugin receive all internal objects of category "task" one-by-one.)

The module _M_ can contain **other functions**: if they are not decorated with `@plugin`, they will _not_ be considered plugins, but they can still be used by a function that is a plugin.

You can also have **multiple `@plugin`-decorated functions** in the same module: they will _all_ be plugins **under the same name**, but their relative order of execution is not specified.
For that reason, if multiple plugins should be executed one after the other in a specific order, they should be **implemented in different modules**.

### Name resolution

Let's say our `mod/sub.py` file contains a plugin function called `my_plugin` as in the previous section.

Let's also assume that your Python import path is configured so that you can
execute `from mod.sub import my_plugin` successfully.

You can use this custom plugin by passing its name to Transformer.
Your plugin's name is **not** the name of the function (`my_plugin` or `mod.sub.my_plugin`)
but the name of the module containing it (just `mod.sub`).