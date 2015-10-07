The notifiers project contains two utilities for alerting users to conditions within
a Protex project that indicate the need to take action. 

The conditions checked by the notifier utility are configurable. The available
conditions are: 

 1. Components that have pending IDs. 
 1. Non-approved components. 
 1. License conflicts.

The mechanism used to alert users of the existence of the configured condition(s) depends on the
notifier utility used:

 1. EmailNotifier sends email.
 1. JiraConnector creates or updates Issues in JIRA.

[User Documentation - EmailNotifier](https://github.com/blackducksoftware/notifiers/wiki/README_EmailNotifier)

[User Documentation - JiraConnector](https://github.com/blackducksoftware/notifiers/wiki/README_JiraConnector)

[Release Notes](https://github.com/blackducksoftware/notifiers/wiki/Release-Notes)

[Developer Documentation](https://github.com/blackducksoftware/notifiers/wiki/Developer-Documentation)
