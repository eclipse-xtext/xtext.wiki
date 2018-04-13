# Xtext Jenkins

## Jobs

### simrel-tests
The simrel-tests job analyzes a p2 repository from another job using the CBI analyzer tools. The tests produce reports and are executed as JUnit tests. When the checks detect errors these are report as test failures and mark the build unstable.

This job is triggered by job nightly-deploy.

