The following steps have been agreed on how to handle incoming PRs 

**Team "Editorial/Redaktion"**
* discuss/decide upon whether or not the additional functionality is a desired enhancement of Boost Union, if not --> communicate to PR owner
* if desired, check if an issue exists, if not --> issue creation by us or by PR owner, link to PR via keyword "resolves #ISSUE-NUMBER" 
* check in the body of the PR whether all automated checks have been passed, if not --> communicate to PR owner, if necessary contact DEV team for help
* if it is decided that the PRs functionality is a desired enhancement of Boost Union and all checks have been passed, change issue status to "ready for test" 

**Team Testing**
* functional testing (issue status: in progress testing)
* if there are issues with the PRs functionality --> documentation and communication to PR owner, set status of issue to "In progress DEV"
* if Team Testing has no issues, hand over to Team Peer Review and set the issue status to: "Ready for Peer Review"

**Team Peer Review**
* Team Peer Review has documented the review process on a [separate wiki page](https://github.com/moodle-an-hochschulen/moodle-plugin-maintaining/wiki/Check-list-for-peer-reviewing-patches-and-pull-requests)
* As soon as the PR is merged, schedule the backport and set the issue status to: "Ready for Backport"
* As soon as the PR is backported, add testing instructions to the PR for the release test:
```
Testing instructions:
* Test steps: <Add steps here>
* Related documentation: <Link to README>
* Differences on Moodle 4.2 and 4.1: None
```
and hand over to Team Testing and set the issue status to: "Ready for Release Test"