# Development workflow

To continue development of the PROST planner, we use an additional (private) development repository [prost-dev](https://github.com/thomaskeller79/prost-dev/). If you have not been granted access so far please write an email to [Thomas Keller](mailto:tho.keller@unibas.ch).

Additionally, we use the [issue-tracker](https://github.com/prost-planner/prost/issues) of the (non-dev!) repository to discuss all plans, changes and progress. As the repository is public, the issue-tracker is public as well.

If you are about to develop some enhancement or fix some bug, you should stick to the following workflow:

1. If there is no issue in the issue-tracker for your bug or feature, open one.

2. Switch to the default branch of the prost development repository (``$ git checkout master``) and update to the latest version (``$ git pull``).

3. Create a new branch. If the issue you are working on is **issue #x** in the issue tracker, name the branch **issue-x**. Please make sure that the name is (really!) the word "issue", followed by a minus sign, followed by the number. Assuming you work on issue 42, the following command creates the correct (local) branch: `` $ git checkout -b issue-42 ``.

4. <s>Make an empty commit that indicates work on this issue is started with ``git commit --allow-empty -m "Started issue-42 branch."``.</s> <br>
To be able to determine which commits belong to which issue even after merging into master, every commit message in issue branch issue-x must start with "Issue-x: " followed by a text explaining what was done.

5. We recommend to follow a test-driven development workflow. A tutorial on how to add unit tests in the planner can be found [here](../UnitTests).

6. Resolve the issue in the branch. If there are open questions, discuss in the [issue-tracker](https://github.com/prost-planner/prost/issues) of the prost repository.

7. Always make sure that your changes are compatible with the [coding style](../CodingConventions).

8. If you would like to share your code (because the issue is resolved or for some intermediate discussion), push your changes to the prost-dev repository with `` $ git push --set-upstream origin issue-42``. The parameters after "git push" are only necessary the first time you push a branch to the prost-dev repository. Before you push, you can clean up your commit history with `git rebase` as described [here](https://www.atlassian.com/git/tutorials/merging-vs-rebasing). Please note that this can also be used to prepend "Issue-x: " to commit messages where you forgot this prefix.

9. If you would like to have someone look at your code _even though the issue isn't fixed yet_, find a reviewer who agrees to review your code and use a pull request to discuss the current state of the work. The pull request is declined at the end of the discussion.

10. Once you implemented everything make sure that your branch is up to date with the default branch. This can be achieved with `git rebase master`. Manage all conflicts that arise.

11. Before the final review, run experiments. Make sure to use meaningful configurations. If in doubt, it makes sense to have configurations such that all of the following THTS ingredients are included at least once:
    * Action Selection: UCB1
    * Outcome Selection: MC, UMC
    * Backup Function: MC, MaxMC, PB
    * Initializers: Expand, Single
    * Heuristic for Initializers: IDS, Uniform, MLS, RandomWalk
    * Recommendation Functions: EBA, MPA
    * Also make sure to use the IPC2011 and IPC2014 configurations. If the planner becomes significantly worse, find out why this is the case and fix it.

12. Find a reviewer for the final review and submit a pull request.

13. Discuss the implementation with that reviewer and make final adaptions based on the discussion. In some cases, it might make sense to divide the requested changes into subtasks that are dealt with in temporary branches that branch off the issue branch. As a naming convention, we name these branches issue-<num>-review-<num2>, where <num> is the current issue and <num2> an increasing counter starting with 1. The advantage is that the reviewer can easily have a look at the changes again in a new pull request that compares issue-<num> with issue-<num>-review-<num2>. Make sure that commits in this new branch do ***not*** start with "Issue-<num>-review-<num2>:", but still with "Issue-<num>:". When everyone involved is happy with the subtask, we merge the branch issue-<num>-review-<num2> back into issue-<num> with a "fast-forward" merge, i.e. such that there is no separate commit message for the merge. In the case that the branch issue-<num>-review-<num2> branches off the head of issue-<num>, this is possible with

```
git checkout issue-<num>
git merge --ff-only issue-<num>-review-<num2> 
git push
git push -d origin issue-<num>-review-<num2>
git branch -d issue-<num>-review-<num2>   
```

If someone worked on the issue-<num> branch in the meantime, rebase the issue-<num>-review-<num2> branch to the head of issue-<num> beforehand (untested).

14. If anything important comes up during discussion (either in the pull request between issue-<num> and master, or in a subtask pull request between issue-<num>-review-<num2> and issue-<num>), make sure to add a note in the issue tracker as the pull request discussion will not be archived.

15. When the developer and the reviewer agree that the issue is resolved, the reviewer closes the pull request by merging the code into the master branch of the prost-dev repository. Delete the branch after performing the merge (github asks this after having merged).

16. The reviewer pushes the updated default branch to the prost repository via ``git push https://github.com/prost-planner/prost master:master`` or ``git push git@github.com:prost-planner/prost.git master:master``.

17. The reviewer closes the issue in the issue tracker and adds a link to the hash of the merge commit.