> This is a working draft

# Versioning
The versions are tagged following the pattern:

`major.minor.patch[-release[ctr]]` (releases with 3 numbers will be tagged, but it can be also used to point other fix points in the tree)

It has been thought to follow [semantic versioning](https://semver.org/), where they mean:
* major: change when API changes would brake compatibility.
* minor: new functionalities with backwards compatibility.
* patch: bug fixes (with backwards compatibility).
* release: development stage that could be. By now only using _alpha_, or not present in final releases
* ctr: release counter within the release category, due to fixes on the development

## [GitHub Flow](https://guides.github.com/introduction/flow/) and [bumpversion](https://github.com/peritus/bumpversion):
This document has been written when the _skippy_ is in version '1.4.5-alpha0'.

If there is a bug fix to work or a feature to develop, the developer will have to create a branch for this purpose. With in this branch, the _ctr_ can by used freely by the developer to distinguish the progress, specially if one needs or likes to tag something. **Note** that two or more parallel branches fixing different things and/or developing independent newer features, could share a version number.

Once the branch has completed its purpose, then the developer opens a pull request (PR). The code review starts here and perhaps some _ctr_ increases. When it's done and the PR is accepted, there is a version bumping following the semantic versioning: (and this is **important**) with flow from the master branch. That is to say, if the branch has started long a go, there may be a jump in the versioning, because what matters is the versioning in the master branch.

## Using [bumpversion](https://github.com/peritus/bumpversion):

To increase the counter of the alpha version:

`$ bumpversion ctr`

so then, the version becomes the '1.4.5-alpha1', and so on.


If the development of new features or bug fix closes, then starts the release process:

First with the increase of the `minor` or `patch` number with:

`$ bumpversion minor|patch`

To then release with:

`$ bumpversion release`

so then, the version becomes the '1.4.6' or '1.5.0'.


