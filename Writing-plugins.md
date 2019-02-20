If the plugins that come with Transformer (or that you find on PyPI) don't
cover your use-cases, you can implement and use your own plugins.

### High-level design

Transformer converts data from a HAR file into a locustfile:

_TODO: add diagram_

A plugin is a piece of code that is called by Transformer during processing and
updates some data.
We can zoom in the "Transformer" part of the diagram:

_TODO: add diagram_

### Implementation details