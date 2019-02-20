If the plugins that come with Transformer (or that you find on PyPI) don't
cover your use-cases, you can implement and use your own plugins.

### High-level design

Transformer converts data from a HAR file into a locustfile:

_TODO: add diagram `images/transformer-design-simple.svg`_

Internally, the HAR data is first converted into an intermediate data structure, which is easier to manipulate than JSON (from HAR files) or Python code (of a locustfile).
We can zoom in the "Transformer" part of the diagram to see it (it's the "internal objects" part):

_TODO: add diagram `images/transformer-design-internal-objects.svg`_

These internal objects belong to one of the following categories:
- **Tasks**: What you put in a simple [Locust TaskSet][taskset]: an atomic action, represented by a simple HTTP request and some pre-/postprocessing code.
- **Scenarios**: How are structured your HAR files with respect to each other, for instance [the per-country, per-segment hierarchy from the _Hierarchical scenarios_ example](Hierarchical-scenarios). A Scenario is a [tree][] containing tasks or more specific scenarios.
- **Python syntax tree**: Towards the end of the Transformer conversion, tasks and scenarios are converted into "abstract" Python code but not yet written in a locustfile. At this stage, any part of the future locustfile can be programmatically modified via the syntax tree. Later, this syntax tree will be converted into concrete Python code written with actual characters.

[taskset]: https://docs.locust.io/en/stable/writing-a-locustfile.html#taskset-class
[tree]: https://en.wikipedia.org/wiki/Tree_(data_structure)

Plugins are pieces of code that modify these internal objects before Transformer converts them into a locustfile:

_TODO: add diagram `images/transformer-design-plugins.svg`_

Depending on what a plugin has to do, it will modify a specific subset of these internal objects.
For example, an authentication plugin could target only tasks that make requests to a specific URL.
It would not need to modify scenarios or Python code.

To let Transformer know that this plugin must be executed with task objects passed as input (and not, say, scenario objects), the plugin's author must announce that **the plugin satisfies a specific contract**: the "OnTask" contract.

### Implementation details

