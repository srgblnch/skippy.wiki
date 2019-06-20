The _feature requests_ could be grouped, so prepare first a branch for the next *minor* version increase (or *major* if the changes could break compatibility) to then, from this branch create individual branches for each of the features.

Zum biespiel, at the time that this is being written, the release is the `1.4.5` and there is a bug-32 branch `1.4.6-alpha0`. There should be a new branch `1.5.0-alpha0` where all the features to implement for the future release MUST fork.

Each of the branches from the next-release SHOULD have in the name a reference to the issue number.
