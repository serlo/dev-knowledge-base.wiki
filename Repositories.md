## TL;DR

### GitHub Settings

* Options
  * If needed, enable wikis
  * Restrict editing to users in teams with push access only
  * Enable issues
  * Disable projects (if needed, use [org-level projects](https://github.com/orgs/serlo-org/projects) instead)
  * Enable vulnerability alerts
  * Only allow merge commits
* Collaborators & teams
  * Give relevant dev teams "write" permission (resp. create a new one if there is no suitable existing one)
  * Give relevant orga teams "read" permission (resp. create a new one if there is no suitable existing one)
  * If needed, give individuals "admin" permission
* Branches
  * Default branch: `development`
  * Protected branch: `development`
    * require pull request reviews before merging
    * require status checks to pass before merging
    * require branches to be up to date before merging
  * Protected branch: `master`
    * require status checks to pass before merging
    * restrict who can push to matching branches
    * require branches to be up to date before merging

### Changelog

* [Keep a CHANGELOG.md](https://keepachangelog.com/en/1.0.0/)

## Branches

Repositories should follow [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/), i.e.
* have a `master` branch representing the current production release
* have a `development` branch reflecting a state with the latest delivered development changes for the next release and should be deployable in principle (e.g. CI status checks succeed)
* branches for new features or fixes branch off from `development` and get merged into `development` via pull requests when they are finished (e.g. CI status checks succeed, positive pull request review)
* on release, `development` basically gets merged into `master` (including a tagged release commit, e.g. containg the updated changelog and new version)

## Changelog

Repositories should [keep a CHANGELOG.md](https://keepachangelog.com/en/1.0.0/). The changelog on `development` should list the unreleased changes that get tagged with release number and date on release.

## Setup Org-Level Projects

The [org-level projects](https://github.com/orgs/serlo-org/projects) have 4 columns which should be setup with automation using the following options:
* Column `Priority list`:
  * Preset: To-Do 
  * Issues: Newly added, Reopened
  * Pull Requests: -
* Column `In progress`:
  * Preset: In progress
  * Issues: -
  * Pull Requests: -
* Column `In code review`:
  * Preset: In progress
  * Issues: -
  * Pull Requests: Newly added, Reopened
* Column `Done`
  * Preset: Done
  * Issues: Closed
  * Pull Requests: Merged, Closed with unmerged commits