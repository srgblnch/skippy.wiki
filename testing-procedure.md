The sources contain a tester directory. To launch the necessary test, after left the module in a place that python can access (like can be a `python setup.py install --user` or `--root=.` and manually set the python path), one can launch the tester:

`python tester/fakeInstrument.py`

This test will create an ephemeral tango device that will be destroyed at the end. There will be a summary with the passed tests, but if any of then doesn't pass then the process will stop there.

In case one likes to, after the test (even if it ends satisfactorily or not), continue playing with the testing structure, one can call the python script with `--no-remove`. This will keep the script working at the end of the test, and one can work with the ephemeral device. Remember that this access will be even if the tests have passed or not, and everything will be cleaned when the test is interrupted with `Ctrl+c`.

scpilib logs can be found in `/tmp/log/SkippyTester/SkippyTester.log`.