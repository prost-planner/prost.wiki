# Development workflow

TODO: Update this!

To continue development of the PROST planner, we use an additional (private) development repository [prost-dev](https://github.com/thomaskeller79/prost-dev/). If you have not been granted access so far please write an email to [Thomas Keller](mailto:tho.keller@unibas.ch).

Additionally, we use the [issue-tracker](https://github.com/prost-planner/prost/issues) of the (non-dev!) repository to discuss all plans, changes and progress. As the repository is public, the issue-tracker is public as well.

If you are about to develop some enhancement or fix some bug, you should stick to the following workflow:

1. If there is no issue in the issue-tracker for your bug or feature, open one.
2. Update to the latest version of the prost development repository, e.g. with ```$ hg pull``` and switch to the default branch with ``` $ hg up default ```
3. Create a new branch. If the issue you are working on is **issue #x** in the issue tracker, name the branch **issue-x**. Please make sure that the name is (really!) the word "issue, followed by a minus sign, followed by the number. Assuming you work on issue 42, the following command creates the correct branch: ``` $ hg branch issue-42 ```
4. Commit the new branch **without changing any files** with ``` $ hg commit -m "Started issue-42 branch." ```
5. Resolve the issue in the branch. If there are open questions, discuss in the [issue-tracker](https://bitbucket.org/tkeller/prost/issues) of the prost repository.
6. Always make sure that your changes are compatible with the [coding style](Coding-conventions).
7. If you would like to share your code (because the issue is resolved or for some intermediate discussion), push your changes to the prost-dev repository with ``` $ hg push --new-branch ```. The "--new-branch" option is only necessary the first time you push a branch to the prost-dev repository.
8. If you would like to have someone look at your code _even though the issue isn't fixed yet_, find a reviewer who agrees to review your code and use a pull request to discuss the current state of the work. The pull request is declined at the end of the discussion.
9. Before the final review, add some or adapt existing [unit tests](Unit-tests) for your code. (*Ignore this entry as long as we haven't found a satisfying solution how to create unit tests.*)
10. Before the final review, run experiments. Make sure to use meaningful configurations. If in doubt, it makes sense to have configurations such that all of the following THTS ingredients are included at least once:
    * Action Selection: UCB1
    * Outcome Selection: MC, UMC
    * Backup Function: MC, MaxMC, PB
    * Initializers: Expand, Single
    * Heuristic for Initializers: IDS, Uniform, MLS, RandomWalk
    * Recommendation Functions: EBA, MPA
    * Also make sure to use the IPPC2011 and IPPC2014 configurations. If the planner becomes significantly worse, find out why this is the case and fix it.
11. Find a reviewer for the final review and submit a pull request. 
12. Discuss the implementation with that reviewer and make final adaptions based on the discussion. If anything important comes up during discussion, make sure to add a note in the issue tracker as the pull request discussion will not be archived.
13. When the developer and the reviewer agree that the issue is resolved, the reviewer closes the pull request by merging the code into the default branch of the prost-dev repository. Please make sure that the issue branch is closed (this is a bitbucket option).
14. The reviewer pushes the updated default branch to the prost repository via ```hg push --branch default --new-branch ssh://hg@bitbucket.org/tkeller/prost```
13. The reviewer closes the issue in the issue tracker and adds a link to the hash of the merge commit.