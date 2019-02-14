It may be the case that all your scenarios cannot be treated the same:

- some only apply to _a part_ of your load test target,
- some should run _more often_ than others.

For instance, the Zalando website works differently depending on its top-level
domain: zalando.**fr** has an additional step before payment compared to zalando.**de**.
This requires using different scenarios (i.e. different HAR files) depending on
the tested domain.
Moreover, to execute a realistic load test, we need to produce much more traffic
targeting certain countries (i.e. groups of scenarios) than others.

To accommodate this way of working, our HAR files are organized in country-specific
directories, each of which is potentially associated to a specific "weight"
according to the relative amount of traffic expected:

```
scenarios/
├── Germany/
│   ├── scenario_1.har
│   ├── scenario_2.har
│   └── scenario_2.weight
├── Germany.weight
├── Switzerland/
│   └── scenario_1.har
└── Switzerland.weight
```

The "weight file" of directories (`Germany.weight`, `Switzerland.weight`) are
similar to [scenario weight files](Specifying-weights) but apply to the whole
directory (relatively to other directories of the same level).
Thus, in the previous example, if `Germany.weight` is `6` and
`Switzerland.weight` is `2`, then Germany scenarios will be executed (in total)
3 times more (6 / 2) than Switzerland scenarios.

Just like for HAR files, a directory without a weight file has a weight of 1.

Scenarios can be arbitrarily nested, allowing you to organize and weight them as
you want:

```
scenarios/
├── Germany/
│   ├── beauty/
│   │   └── checkout.har
│   ├── kids/
│   │   └── frontpage.har
│   ├── kids.weight
│   └── scenario_1.har
├── Germany.weight
├── Switzerland/
│   └── scenario_1.har
└── Switzerland.weight
```

To represent this, Transformer will produce nested
[Locust TaskSets](https://docs.locust.io/en/stable/writing-a-locustfile.html#tasksets-can-be-nested)
in the resulting locustfile.