**Thank you for your interest in Transformer! Your contributions are highly welcome.** :tada:

There are multiple ways of getting involved:

<!-- toc -->

- [Report a bug](#report-a-bug)
- [Suggest a feature](#suggest-a-feature)
- [Contribute code](#contribute-code)
  * [Workflow](#workflow)
  * [Setting up a dev environment](#setting-up-a-dev-environment)
  * [Conventions](#conventions)
  * [Commit messages](#commit-messages)
  * [Sign your work](#sign-your-work)

<!-- tocstop -->

Make sure you always follow our simple **[code of conduct][coc]**.
If you need help, please reach out to us by [opening an issue][new-issue].

[coc]: https://github.com/zalando-incubator/Transformer/blob/master/CODE_OF_CONDUCT.md

## Report a bug

[issues]: https://github.com/zalando-incubator/Transformer/issues
[new-bug-report]: https://github.com/zalando-incubator/Transformer/issues/new?labels=bug&template=bug_report.md

Reporting bugs is one of the best ways to contribute.
Before creating a bug report, please check that an [issue][issues] reporting the same problem does not already exist.
If there is such an issue, please add your information as a comment.

To report a **new** bug, **[open an issue][new-bug-report]** summarizing the bug, and set the label to "bug".

If you want to provide a fix along with your bug report: That is great!
In this case, please send us a **pull request** as described in the [Contribute Code](#contribute-code) section.

## Suggest a feature

[new-feature-req]: https://github.com/zalando-incubator/Transformer/issues/new?template=feature_request.md&labels=enhancement

To request a new feature, **[open an issue][new-feature-req]** and summarize the desired functionality and its use case.
Set the issue label to "enhancement".

## Contribute code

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

### Workflow

[new-issue]: https://github.com/zalando-incubator/Transformer/issues/new/choose
[new-pr]: https://github.com/zalando-incubator/Transformer/compare
[git-bisect]: https://git-scm.com/docs/git-bisect
[maintainers]: https://github.com/zalando-incubator/Transformer/blob/master/MAINTAINERS

- Check the list of **[open issues][issues]**. Either **assign an existing
  issue to yourself**, or **[create a new one][new-issue]** that you would like work on, and
  discuss your ideas and use cases.

  It is always best to **discuss your plans** beforehand, to ensure that your
  contribution is in line with the goals of the project.

- **Fork** the repository on GitHub.
- Create a **topic branch**, like `my-feature`, from where you want to base
  your work (usually from `master`): `git checkout -b my-feature`.

  Push that branch on your fork: `git push -u my-fork my-feature`.

- Open a **[new pull request][new-pr]**, label it "work in progress" and outline
  what you will be contributing: which [issue][issues] are you solving and how?
- [Get the necessary tools](#setting-up-a-dev-environment).
- Make commits of **logical units**:
  we should be able to use [`git bisect`][git-bisect] to find the origin of bugs.
  Make sure you **[sign-off](#sign-your-work)** on your commits: `git commit -s`.
  And finally, please write **[clear commit messages](#commit-messages)!**
- Check that all **tests** (including your new ones) still pass, and that
  the **linters** are still happy: `make test lint`.
  If this fails on your local machine, there is a good risk that it will also
  fail on Travis, preventing your pull request from being merged.
- Project maintainers might **comment on your work** as you progress.
- When you are done, remove the "work in progress" label and ping the maintainers
  for a **review**.
- Your pull request must be approved :thumbsup: by two [maintainers][] before it is merged.

Thanks for your contributions!

### Commit messages

Your commit messages ideally can answer two questions: **what** changed and **why**.
The subject line should feature the “what” and the body of the commit should
describe the “why”.

### Sign your work

All contributions (including pull requests) must agree to the Developer
Certificate of Origin (DCO) version 1.1.
This is exactly the same one created and used by the Linux kernel developers and posted on
http://developercertificate.org/.
This is a developer's certification that he or she has the right to submit the patch for inclusion into the project.
Simply submitting a contribution implies this agreement.
However, please include a "Signed-off-by" tag in every patch (this tag is a conventional way to confirm
that you agree to the DCO):

```
git commit -s
```

You can automate this with a [Git
hook](https://stackoverflow.com/questions/15015894/git-add-signed-off-by-line-using-format-signoff-not-working).


**Have fun, and happy hacking!**