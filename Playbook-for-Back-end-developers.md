# Playbook for Back-end developers

## Prerequisites:
* Java 8 - [https://www.oracle.com/technetwork/java/javase/downloads](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Docker - [https://www.docker.com/get-started](https://www.docker.com/get-started)
* IDE - IDE should be configured to use project checkstyle ([checkstyle.xml](https://github.com/xm-online/xm-online/blob/master/assets/qa/checkstyle.xml))

## Theses
### Git workflow
#### General flow rules
* For new [TASK] or [DEFECT] shall be created in a new branch.
* The branch shall be created from master and default branch name shall not be changed.
* To follow TDD practice, create Unit or Integration Test for your feature and commit to the branch.
* Fix the test.
* Create MR (Merge Request) to merge from feature branch to master.
* Add a link to ticket id and a brief summary of changes to MR description.

#### Branching Conventions
Feature branch name and related Merge Request (MR) should be in the format:
* `feature/<task id - optional>-<task name with dashes to separate words>`
  * Examples:
    * `feature/some-task-name`
    * `feature/112-some-other-task-name`

### Checklist
#### Coding Conventions
* Checkstyle rules validation. Follow Google Java Style with changes:
  * change tab size from 2 spaces to the more common 4 spaces
  * and maximum 120 letters in line
* JSON shall be created with camelCase according to Google JSON Style 
* Use Java 8 features when they are the correct choice, not simply the newer choice. For example, if one needs to iterate over the items in a list and execute 3-5 lines of code, a lambda for loop offers little to no benefit and may be more difficult to debug than a standard java loop.
* REST APIs should be documented using swagger either via a manually created swagger.json or through annotation analysis of the REST controller.
* Avoid code duplication in both live codes and in tests. If a block of code is repeated in more than two test cases, take the time to refactor.
* Delete dead code and avoid writing methods that will not be used, for examples setters that are not called
* Code quality validation should be based on SonarQube quality gate in all deploy.
  * 0 Blocker and Majors.
  * Technical Debt not more than 10 days for the project.

#### Dependencies and Builds
* Spring-boot plugin for Gradle - this simplifies dependencies and packaging of spring boot applications you should make use of it.
* Use of apache commons and guava is encouraged.
* Use of Lombok is encouraged as well as the Lombok plugin for Gradle.

#### Management of Data Stores
* Data schema can accommodate UTF-8 characters and that strings are not reduced to lower ASCII anywhere in the dataflow.
* We follow the convention of naming database objects as the singular to match the Java object name. For example, if the Java object is User the table name is also User (not Users).

#### Unit and Integration Testing
* Code Coverage is 80+% line and methods.
* All public APIs (REST endpoints for example) must have at least one test case. If there are common failure (negative) scenarios, such as an invalid parameter value, those negative cases should be tested as well.

#### REST API Design
* REST APIs should return HTTP status codes in the case of errors. 4xx if the error was caused by a invalid client request or 5xx if there was an internal error processing the request.

#### Errors and Error Handling
* Errors should not be swallowed or hidden. If the system is in error, do not swallow the error and continue. Report the error and stop if the error could cause invalid or incorrect output.

#### Deployment and Docker Best Practices
* The component should also include a developer friendly docker-compose.yml that includes the necessary infrastructure dependencies for a developer to run locally and completely independent from servers.
* All deployments are performed using Docker images, the Gradle build should be capable of creating a docker image for the application.
* The same docker image should be usable in all environments. You should not package a new build or image for dev, staging, and prod as this can invalidate testing.
* It’s important to include the git revision (sha1) in either packaged java jar/war artifacts, ideally in the meta-inf, in the docker image metadata or both places. This will save considerable time when trying to determine which version of code is being run in production if a defect is found

#### Scalability and Transactional Integrity
* Keep transactions locks small/short - if an API call updates database state, it should try to update or create a single item.
* Hold no state on the server between API calls, push the state to the client application instead of keeping it in memory.

#### Security and Permissions
* Clear text passwords should never be printed out to log files (you can mask them or blank them out)
* Clear text passwords should never be stored in the database without being salted (if you only need to use the password to verify a user entered password) or encrypted (if it has to be retrieved in and sent to another system). If encrypted, the encryption key should be stored in a config file that is not checked in with the source code.
