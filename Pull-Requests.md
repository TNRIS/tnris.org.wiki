![pretty pull request workflow diagram for your visual pleasure](https://tnris-public-data.s3.amazonaws.com/github/IMG_20190709_095620.jpg)

__Source__: https://blog.axosoft.com/pull-requests-gitflow/

__Note__: See the [Benefits of pull requests](Pull-Requests#user-content-benefits-of-pull-requests) section on this wiki page for reasons the TNRIS website uses pull requests during development.

## What is a pull request?
A pull request is a development process that provides a platform for discussion and review of a completed feature. Its purpose is to notify team members that the feature has been completed and it is open for discussion or modifications. The discussion usually occurs to improve the quality of the code; it is basically a code review process.

## What needs to be done before creating a pull request?
1. Commit code in your feature [git-branches](https://support.gitkraken.com/working-with-repositories/branching-and-merging/#branches). Note that a feature can have any number of commits.
2. Commits made in the branch only reflect changes on the local machine (i.e. your machine). So, the commits need to be pushed to the remote branch.
3. Then, you’re ready to [git-rebase](https://support.gitkraken.com/working-with-repositories/branching-and-merging/#rebasing) your branch. Rebasing is required if any new pull requests were merged after you had taken the feature branch.
4. After rebasing, any conflicts that arise need to be resolved, and the code needs to be pushed back to the remote branch.
5. Finally, it’s time to create a pull request.

__Note__: Pull requests require two distinct branches. There needs to be a difference in the code between the taken branch and source branch in order to create a pull request.

## Pull request process
1. When creating a pull request, you add a brief overview of your feature, select the branch to which the code needs to be merged, and select the assignee who will be reviewing it.
2. Once a pull request is created, it is open for discussion or modifications.
3. Sometimes conflicts occur after creating a pull request, and you must resolve these conflicts. Possible causes of conflicts are discussed later in this article.
4. Usually, the assigned person reviews the code, but it is not mandatory that only the assignee performs the review. Any team member can participate in the review process and give their feedback or discuss potential modifications to the code.
5. Any feedback or modifications are added in the form of comments near the code line.
6. The developer resolves comments and replies to the reviewer.
7. This process continues until all comments are resolved.
8. Once all discussions are resolved, the code is merged to the branch that was selected when the pull request was created.

__Note__: Pull requests can be made for any branch. Usually, pull requests are made for the source branch. Sometimes it is okay to close a pull request without merging it. This usually occurs when a feature is dropped.

![git-flow-pr](https://blog.axosoft.com/wp-content/uploads/2018/03/FlowChart-701x1024.png)

## What are merge conflicts and when do they occur in a pull request?
To better explain what conflicts are, consider a scenario where developer A takes a branch, feature A, from the develop branch. Another developer, developer B, takes a branch, feature B, from the develop branch.

Now both developers work on their respective feature branches. Developer A modifies a line or a block of code in the feature A branch. Developer B also modifies the same block of code that developer A has modified but in the feature B branch.

After completing their features, both developers create pull requests to the develop branch; let’s call them pull request A and pull request B. Then, a reviewer merges pull request A. Once pull request A is merged, a conflict arises in pull request B because the same block of code was modified by both developers.

To resolve the conflict, developer B must rebase the feature B branch by retrieving an update from the develop branch (i.e. the source branch). After retrieving the update, developer B faces code conflicts in their local copy of the branch. Now they must resolve the conflicts and again, commit, and push code to the remote develop branch. Now the code is free of conflicts, so pull request B can be merged by the reviewer.

## Pull requests in a Gitflow model
__develop branch__: A pull request is created by developers from their respective feature branches to merge code to the develop branch. Usually, a pull request is created after features are completed. A pull request is merged to the develop branch by the reviewer. In most cases, a reviewer is a technical lead.

__release branch__: A pull request is created by a developer from a feature or bugfix branch to merge code to the release branch. Usually, the pull request is created during release time when a bug needs to be fixed in the release branch. The pull request is merged by the technical lead.

__master branch__: A pull request is created by a technical lead or developer from the release branch to merge code to the master branch. Usually, the pull request is created during release time when the code is ready for deployment. The pull request is merged by the next-level person or the technical lead who created it.

__hotfix branch__: A pull request is created by developers from their respective bugfix branches to merge code to both the master and develop branches. Usually, a pull request is created to provide a critical fix in deployed code. The pull request is merged by a reviewer. In most cases, a reviewer is a technical lead. This merge request should be reviewed with more care as it will directly merge code to the master branch.

__Note__: Although it is possible to skip pull requests and push code directly to branches, pull requests shouldn’t be avoided as they provide better quality and stability for code.

## Benefits of pull requests
- Use this collaborative platform to discuss potential modifications to the code.
- Improve code quality.
- Simplify the process of receiving feedback from the reviewer.
- Address feedback easily in-line near the relevant code.
- Provide better stability for the code.