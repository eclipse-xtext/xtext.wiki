# Committer and Contributor Stories

This page explains common tasks related to working with Xtext's source code.

## Set up your Eclipse Workspace using OOMPH
(explanation may be repository specific)

## Committing
1. make sure there is a Github issue for what you want to work on
2. assign the issue to you
3. create a local git branch
4. implement your change
5. push the branch into the repository
6. [Jenkins](http://services.typefox.io/open-source/jenkins/) will automatically create a job for your branch an build it
7. if, and only if, all tests have passed, create a pull request and ask somebody who is familiar the code you modified to review it
8. if the reviewer approves, merge