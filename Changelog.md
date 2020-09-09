This page lists recent major planner changes to the planner.


### Commit [6a3ee67](https://github.com/prost-planner/prost/commit/6a3ee67445a32ecf213163d96359391df149154f) (09 September 2020):

This rather large changeset is mainly concerned with changes to the parser component of the planner. The major changes are:

- The planner makes now use of c++17 features (and therefore requires a compiler with c++17 support).
- The planner now uses the [Z3 theorem prover](https://github.com/Z3Prover/z3) for important components of the rddl parser. Installation instructions have been updated, both in the README file and in the wiki.
- If possible, the rddl parser now compiles binary action fluents into finite-domain action fluents ([issue 102](https://github.com/prost-planner/prost/issues/102)). To disable this compilation use the parser argument `-fdrActions 0`, e.g. `./prost.py elevators_inst_mdp__1 --parser-options "-fdrActions 0" [PROST -s 1 -se [IPC2014]]`.
- Almost all code concerned with the rddl parser received a major refactoring. As a result, parser components are now more modular and received a lot of additional documentation.

Developer note: the code review discussion for this pull request exceeded 400 comments.


***

### Commit [ad70a89f](https://github.com/prost-planner/prost/commit/ad70a89f578c7711c8c90730e5e571f56b9162e7) (02 July 2020):

This changeset is concerned with the way experiments are performed and evaluated with Prost. The major change is that all experiment scripts have been removed. We now recommend to use the (newly created) [prostlab](https://github.com/prost-planner/prostlab) framework to perform and evaluate experiments. 


