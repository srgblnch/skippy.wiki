To proceed with a bugfixing one should first create a branch from the point where the bug likes to be fixed.

`$ git checkout -b bug-NN`, where NN is the issue number in the project.

Then:
1. One MAY call `bumpversion patch` in order to increase the patch number for the bugfixing and have the alpha element.
2. it SHOULD be written a new test that reproduces the problem (this involves the [[testing procedure]]).
3. modify the part of the code (in skippylib and/or in skippy) that fixes the problem.
4. check that this change satisfies the test and all the other existing tests.
5. Send the pull request.


