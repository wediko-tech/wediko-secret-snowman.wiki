# Wediko Secret Snowman - ID8

We're helping kids get Christmas gifts and such.

## Ecosystem
### Github
Source control and diffing service. [Link here](https://en.wikipedia.org/wiki/Recursion)
### Amazon Web Services
Cloud hosting service. [Link here](https://console.aws.amazon.com)
### Confluence
Project wiki for planning, architecture, and communication with client.
[Link here](https://cs5500.ccs.neu.edu/confluence/display/CS4500SP16TEAM8/ID8+%28Team+8%29+-+Project+Wediko)
### Jira
Issue tracker/workflow manager. [Link here](https://cs5500-jira.ccs.neu.edu/secure/RapidBoard.jspa?projectKey=WED&rapidView=9&view=planning.nodetail)
### Travis CI
Continuous integration service automating deployments and spec runs. [Link here](https://travis-ci.org/ID8-neu/wediko-secret-snowman)
### Slack
Messaging service for day-to-day communication. [Link here](https://cs4500-team8.slack.com/)

## Infrastructure
### Rails
Ruby-based MVC web framework.

### Redis
Ruby-based in-memory key-value store. Reserved for Sidekiq (see below). Running on AWS ElastiCache as `treebeard`.

### Sidekiq
Ruby-based asynchronous worker engine. Runs on separate instances in the Sidekiq layer on AWS OpsWorks. Current worker status can be reviewed here: ([production](http://wediko.steve-pletcher.com/async)|[staging](http://notredditgifts.steve-pletcher.com/async))

### Amazon Product Advertising API
We use the `vacuum` gem to wrap this. Details on the API can be found [here](https://affiliate-program.amazon.com/gp/advertising/api/detail/main.html).

### PostgreSQL
SQL database engine. Running on Amazon RDS on production.

### Active Admin
Admin panel templating/scaffolding too. Info [here](http://activeadmin.info).

### Devise
Authentication and login manager. Info [here](https://github.com/plataformatec/devise).

### Slim
View templating engine. Info [here](http://slim-lang.com/).

### RSpec
Test running DSL and framework. Info [here](http://rspec.info/).

### Capybara
Headless feature spec runner, allows direct programmatic interaction with HTML pages. Info [here](https://github.com/jnicklas/capybara).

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
* Developer submits a pull request to merge their changes with `master`
* Travis runs the unit test suite
* Another developer reviews the code, suggests things to fix, eventually approves
* Pull request is merged by the dev that wrote the code
* AWS deploys the new code to our staging environment automatically

### Steps to get code on Github
```
git checkout master
git pull
git checkout -b branchnamehere
# Make changes, implement features...
# This will push the branch to remote repository (you may have to specify upstream name)
git push origin head
```

### Sweeps
AWS automatically deploys changes to staging, but production is a manual process.

To deploy to production:
* Log into our AWS account (ask Steve or Jonathan for the login)
* Go to OpsWorks
* Select the ID8 Wediko - Production stack
* Go to Apps on the sidebar
* Hit the Deploy button next to the `secret-snowman-prod` app
* Check "Migrate database" and hit Deploy (don't change anything else)
* Wait for the spinners to turn to green checks - if they do, it's deployed!