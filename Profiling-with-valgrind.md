One way to profile Bitcoin XT is by running a QA test through valgrind. Start by writing a QA test for what you want to profile.

Create this script, named `./bin/profile`:

```
#!/bin/bash
valgrind --tool=callgrind bitcoind "$@"
```
The script starts bitcoind with valgrind, passing all parameters to bitcoind.

Now run the qa test, setting `profile` as the environment variable for `BITCOIND`. For example:
`BITCOIND=profile ./qa/pull-tester/rpc-tests.py 32mb-bump`.

After the test finishes there will be a file named `callgrind.out.XXX` (where XXX is pid number of bitcoind). Open this file using [kcachegrind](https://kcachegrind.github.io/html/Home.html). You can also use [gprof2dot](https://github.com/jrfonseca/gprof2dot) to create an svg chart `./gprof2dot.py -f callgrind callgrind.out.x | dot -Tsvg -o output.svg`