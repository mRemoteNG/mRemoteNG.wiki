This page will outline the accepted Git workflow used by members of the project. Please follow these rules as strictly as possible.

Supporting document: <http://nvie.com/posts/a-successful-git-branching-model/>


## Accepted Branches
* master
* develop
* feature
* release


## Master Branch
The master branch (origin/master) represents production-ready code. Each commit in master represents a stable version of the application that has been released to the public.

_Committing code directly to the master branch is not allowed._


## Develop Branch
The develop branch represents the most recent stable development changes. Bugs will inevitably creep into this branch, however the expectation is that the develop branch will always be build-able and run-able. Major issues with new features or improvements should be caught in the feature branches before being merged to develop.

_Committing code directly to the develop branch is acceptable for very small and very low-risk changes._


## Feature Branches
A feature branch represents a specific improvement, bug fix, or new feature implementation. Each feature branch should have a corresponding JIRA ticket to track the work being done. Feature branches exist only as long as the corresponding JIRA ticket is in progress. Once a feature branch is completed, it will be merged back into the develop branch or discarded if the branch was a failure.

_Note: Feature branches should be thoroughly tested before being merged back into develop._

- **May branch off from:** `develop`
- **Must merge back into:** `develop`
- **Branch naming convention:** `<JiraTicket>_<BriefDescription>`
 - examples:
   - `MR-714_App_Crashes_In_KeyboardHook` 
    - `MR-815_MainFormLocation_nullref_on_startup` 

 
## Release Branches
Release branches are used to segregate versions of the code that will soon be released to the public. The only work allowed on release branches are minor bug fixes and metadata updates (version number, build dates, etc). Performing this work on the release branches keeps the develop branch clear for continued improvement and feature requests.
- **May branch off from:** `develop`
- **Must merge back into:** `develop AND master`
- **Branch naming convention:** `release-<Major>_<Minor>`
 - Examples:
   - `release-1_73`
    - `release-2_0`

_Note: Our Jenkins instance cannot handle Git folders. Please do not name release branches `release/vX.XX`_

