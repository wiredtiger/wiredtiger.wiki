This wiki is a guide to contributing to the WiredTiger storage engine. The code in this repository is primarily maintained by MongoDB. For general contact details and references to resources please see the [README](https://github.com/wiredtiger/wiredtiger/blob/develop/README).

The WiredTiger storage engine is written in C with an extensive suite of tests in Python and other languages.

### Contributing to WiredTiger
The engineers working full-time on WiredTiger and MongoDB welcome community contributions! If you’re interested in making a contribution to WiredTiger, please follow the steps below before you start writing any code:

1. Sign the [contributor's agreement](http://www.mongodb.com/contributor). This will allow us to review and accept contributions.
2. Reach out to us to discuss your contribution. Either find an open JIRA ticket for an existing issue and comment on it, or create a new JIRA ticket that describes the change you would like to work on. If in doubt feel free always to create a new ticket.
    * New to WiredTiger development? The [WT JIRA project](https://jira.mongodb.org/projects/WT/issues), tickets of appropriate complexity for new engineers are marked with a “neweng” label.
3. Begin a discussion on the ticket describing the intended changes. WiredTiger developers can help hash out the approach and make sure everyone is on the same page before too much time is spent writing the code changes and associated tests.
   * For bug fixes, the discussion should be a brief one to confirm that your proposed fix makes sense. It is also required to have a reproducer to verify the changes.
   * All syntactic and new feature changes go through our design review process. A WiredTiger engineer will first discuss your proposal to confirm that the implementation fits our product vision. Once you have agreed, this engineer will act as the 'champion' for your proposal in our internal design review process.
4. Make the code changes and open a pull request. Note that almost all changes require tests to ensure that the code works as expected. MongoDB developers will review the code changes and run our automation tests against a patch build. If everything looks good, the pull request can be merged.
   * The detailed test/build information of the pull request can be accessed by following [this section](#wiredtiger-build-information).

### WiredTiger Build Information
WiredTiger build information provides contributors with the list of tests being executed as part of the pull request builds, and details of each test to assist in test failure investigation. Please follow the below steps to access the build information for a given pull request.

1. On the Pull Request page, scroll down to the bottom and locate the checks section. Expand “all checks” and locate the “public-evergreen-build-report” link.

![PR-checks](https://github.com/user-attachments/assets/a27f91f0-c114-4a05-ac1f-5d63405f48b9)

2. Click the “Details” link and it will bring you to a page that contains the WiredTiger build information (in JSON format), including a summary of how many tests failed/passed in the PR build, followed by a task breakdown with details of each task being executed, including display_name, status, revision, artifacts URL, etc. 
   * As noted in the summary section, you can search for a given task name in the test/evergreen.yml file to gain additional context on the task/test. 
   * Note: for Chrome users you may need to tick the “Pretty print” option at the top of the page to get the more human-friendly rendering format :) 

![build-info](https://github.com/user-attachments/assets/1677066f-31d4-466e-a2dc-ac46cc54fd2a)

### Other Resources for help with WiredTiger
**Documentation**

https://source.wiredtiger.com/

**User Group**

https://groups.google.com/group/wiredtiger-users