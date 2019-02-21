Thank you for your interest in Transformer! :tada:

## Submitting issues and pull-requests

**[CONTRIBUTING.md][]** contains details on our **process** for submitting **pull requests**.

Please make sure you always follow our simple **[code of conduct][coc]**.

[contributing.md]: https://github.com/zalando-incubator/Transformer/blob/master/CONTRIBUTING.md
[coc]: https://github.com/zalando-incubator/Transformer/blob/master/CODE_OF_CONDUCT.md

## Playing with the code

### Setting up a dev environment

[Poetry]: https://poetry.eustace.io/docs/#installation

The only required dependency for local development is [Poetry][].

Once you have Poetry, you can simply use `make` to install all necessary dependencies
and run all tests and linters.
This reproduces what will happen in our continuous integration pipeline, so you won't get surprised.

### Conventions

[black]: https://black.readthedocs.io/en/stable/
[flake8]: http://flake8.pycqa.org/en/latest/

- [![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/ambv/black) All source code is formatted using **[black][]**.
- **[flake8][]** must not find any problems.