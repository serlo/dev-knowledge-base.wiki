## TL;DR

### GitHub Settings

* Options
  * If needed, enable wikis
  * Restrict editing to users in teams with push access only
  * Enable issues
  * Disable projects (if needed, use [org-level projects](https://github.com/orgs/serlo-org/projects) instead)
  * Enable security alerts
  * Only allow merge commits
  * Automatically delete head branches
* Collaborators & teams
  * Give relevant dev teams "write" permission (resp. create a new one if there is no suitable existing one)
  * Give relevant orga teams "read" permission (resp. create a new one if there is no suitable existing one)
  * If needed, give individuals "admin" permission
* Branches
  * Protected branch: `master`
    * require pull request reviews before merging
    * require status checks to pass before merging
    * require branches to be up to date before merging

### Changelog

* [Keep a CHANGELOG.md](https://keepachangelog.com/en/1.0.0/)

## Branches

* `master` branch should be in a deployable state all the time (e.g. CI status checks succeed)
* (Pre-)releases should be tagged
* Branches for new features or fixes branch off from `master` and get merged into `master` via pull requests when they are finished (e.g. CI status checks succeed, positive pull request review)

## Changelog

If applicable, consider [keeping a CHANGELOG.md](https://keepachangelog.com/en/1.0.0/). The changelog on `master` should list the unreleased changes that get tagged with release number and date on release.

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