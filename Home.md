# Wediko Secret Snowman - ID8

We're helping kids get Christmas gifts and such.

## Ecosystem
### Github
Source control and diffing service. [Link here](https://en.wikipedia.org/wiki/Recursion)
### Amazon Web Services
Cloud hosting service. [Link TBA]
### Confluence
Project wiki for planning, architecture, and communication with client.
[Link here](https://cs5500.ccs.neu.edu/confluence/display/CS4500SP16TEAM8/ID8+%28Team+8%29+-+Project+Wediko)
### Jira
Issue tracker/workflow manager. [Link here](https://cs5500-jira.ccs.neu.edu/secure/RapidBoard.jspa?projectKey=WED&rapidView=9&view=planning.nodetail)
### Travis CI
Continuous integration service automating deployments and spec runs. [Link TBA]
### Slack
Messaging service for day-to-day communication. [Link here](https://cs4500-team8.slack.com/)

## Change guidelines
* A PR should fix one thing or implement one feature.
* A PR should not be merged until it passes all tests and has been reviewed and approved by at least one more developer.
* A branch should be descriptive in its naming and its objective. It should include the author, a descriptive description of the change being made, and ideally the JIRA ticket associated with the change.
  * Good example: ```git checkout -b jonathan/WED-999/implement-registration-view```
  * Bad example: ```git checkout -b fix-bugs```

## Change life cycle
### New feature
* Developer makes a new branch off `master` (after pulling most up-to-date version)
* \~Coding\~ happens
* Developer submits a pull request to merge their changes with `staging`
* Travis runs the unit test suite
* Another developer reviews the code, suggests things to fix, eventually approves
* Pull request is merged by the dev that wrote the code
* AWS deploys the new code to our staging environment automatically

### Steps
```
git checkout master
git pull
git checkout -b branchnamehere
# Make changes, implement features...
# This will push the branch to remote repository (you may have to specify upstream name)
git push
```

### Sweep
* When ready to release (i.e. changes look good, nothing blows up), a developer submits a pull request from `staging` to `master`
* Same developer looks over it to make sure nothing looks obviously horrible
* Pull request is merged
* AWS deploys the code to production