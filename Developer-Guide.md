Overview over the development process of [alchemlyb](https://github.com/alchemistry/alchemlyb) and [alchemtest](https://github.com/alchemistry/alchemtest). (_The developer guide is an evolving document. Please modify as necessary_.)

# Development

Development happens on the *master* branch. The master branch is supposed to be installable and produce correct results at any time. We therefore insist on merging code that is covered by tests to about 90% coverage level (i.e., 90% of the lines of code are exercised by tests).

## Pull Request, Review, Merge Model

* We use a **Pull Request, Review, Merge** model for code development with continuous integration: code can *only be added to master through a PR*. The PR has to pass
  - **code review** by another developer with write access to the repo
  - **unit tests** (all existing tests pass)
  - **coverage testing** (new code comes with tests to check the majority of its functionality)
* For each PR, the whole test suite is run (on Travis CI). If your PR does not pass tests then it will typically not be accepted. Ask for help (ping other developers with @NAME mentioning them in the comments of your PR).
* PRs are typically merged (or rebased onto master) but sometimes the developer in charge can also decide to squash all commits (especially when there are many incremental commits) in order to keep the history clean.

For more details see [[How to do PRs]].

## Contributing

Fork the repository and [[create a PR|How to do PRs]] or, if you have write access to the repo, create a branch in the repo. Name the branch *issue-XXX-SUMMARY* where you typically reference an issue in the issue tracker and *SUMMARY* is a very short description, e.g., *issue-10-Amber-parser* (to reference issue [#10](https://github.com/alchemistry/alchemlyb/issues/10)).

Discuss all issues related to a PR in the comments to the PR. 

As a new contributor, add yourself to the file `AUTHORS`.

# Release management

* We use [semantic versioning](https://semver.org) MAJOR.MINOR.PATCH (i.e., briefly, major revision changes whenever the API changes in backwards-incompatible manner, MINOR changes for new features, PATCH changes for fixes that correct functionality; as long as MAJOR == 0, we can break the API with increasing MINOR.)
* Finalize CHANGES.
* Releases are cut from the master branch and tagged with *MAJOR.MINOR.PATCH* (note: the release tag *determines* the tag because we use [versioneer](https://github.com/warner/python-versioneer/blob/master/INSTALL.md#post-installation-usage), which obtains the release number from the git tag). We do from the master branch for the **PyPI release**
    1. `git tag <major>.<minor>.<patch>`
    2. `python setup.py sdist bdist_wheel`
    3. `twine check dist/*` (where `*` stands for the specific release!)
    4. `twine upload dist/*`
     
* Note: the tags need to be pushed to GitHub with `git push --tags`. (You can add text to the [releases on GitHub](https://github.com/alchemistry/alchemlyb/releases).) 
* Create a [release on GitHub](https://github.com/alchemistry/alchemlyb/releases); zenodo DOIs and snapshots are automatically minted.
* **conda-forge** packages are built from the [alchemlyb-feedstock](https://github.com/conda-forge/alchemlyb-feedstock), which uses the release on PyPI. Wait for the regro-cf-autotick-bot to create a PR for updating the feedstock, review, and merge. [@jan-janssen](https://github.com/jan-janssen) created the feedstock and owns it; @orbeckst is a maintainer.
* Docs are managed on ReadTheDocs and automatically update.
