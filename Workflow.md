### FOR EACH TASK
![iFlight workflow](http://i.imgur.com/OH3pTXY.png)

#### Create issue
 * The more details in description is highly recommended. This not only helps the assignee, but also the reviewer may have a tight look on the issue, in order to closely reach the expectation.

#### Create pull request
 * Even though your work have not been completed, you should create pull request ASAP because other team members can review it soon and you are able to update code quickly.
 * Please use a hashtag to tag an issue that the pull request belongs to.
 * Please generally describe what you did at your pull request's description so team members can understand well.

#### Commit code
 * Make sure that you added unit tests and integration tests, just in case.
 * Please follow http://betterspecs.org/ to create a great RSpec test suite.

#### CircleCI runs tests
CircleCI helps us check tests and coding style. It'll notify a result on Slack after running completed.
#### Review code
 * **Assignee:** please tag team member(s) to review your pull request.
 * **Reviewer:** give a feedback about the pull request. If it's good, please mark the label *ready to be merged* on it.

#### Merge pull request
 * The pull request must be passed through CircleCI.
 * The pull request was marked *ready to be merged* by reviewer.