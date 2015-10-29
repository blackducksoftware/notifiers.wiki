# JIRA Integration

## Description

The JIRA Connector will read in the configuration file which should contain your Protex connection information and
JIRA details.

You provide your JIRA configuration keys in the configuration file. The JIRA connector will
create JIRA tickets that reflect the Protex project's state.  

The JIRA ticket will be created if any of the specified triggers match the state of the Protex project.
If for example your trigger rules contains CONFLICTS then a JIRA ticket will be created if there are conflicting
components, these components will then be contained inside the ticket description.

Available trigger rules Include:  PENDING (more than zero), CONFLICTS (more than zero), NON_APPROVED (more than zero)
The email will only be *sent* if the trigger rules (see config file) are setup.  So if your template contains
a block for the pending, but your trigger rules are only for conflicts then you will not receive an email even
if total pending is greater than zero.

Every subsequent run will attempt to *search* for the ticket in the JIRA system. Provided the summary name
has not changed, the JIRA Connector will find it and update the description.

### JIRA Integration Ticket per Component

If a comprehensive singular ticket is insufficient and a more granular approach is needed, the following configuration
option can be set to true:

jira.combined.ticket=true

This will then attempt to create a ticket for every single component that matches the trigger rule.  So if post scan
analysis determines there are 35 components with conflicts, 35 individual tickets will be created.  You can preprend
the summary of the ticket by using the configuration option:

```
### For example: BDS Component Information for
jira.default.summary.component=
```

The final summary will be your specified summary plus the component name:version.   All subsequent runs of this utility
will attempt search for the ticket and update the description.

### System Requirements

* Protex 7.0.0 or higher.
* JIRA versions 6.x or higher

### Usage

bin/JiraConnector.sh or bin\JiraConnector.bat 

### Required command line arguments

* -protexProjectName [name of your Protex project]
* -config [path of configuration file] See sample configuration file

### Optional command line arguments

-jiraProjectName [JIRA project name]. 

Using this option enables the JIRA project name to be different from the Protex project name.

## Configuration File

### Required properties:

```
# Your protex server URL
protex.server.name=
# Your protex user 
protex.user.name=
# password for that user
protex.password=

# Specify what conditions should trigger a JIRA update
email.trigger.rules=PENDING,CONFLICTS,NON_APPROVED

# URL for your JIRA server; Make sure there is NO trailing / character
jira.url=
# JIRA user with access to all the projects you are interested in
# This user must have "Edit Issue" permission for the JIRA project.
# One way to do that is to (in JIRA) add the user to the jira-developers group.
jira.admin.name=
# JIRA user password
jira.admin.password=
```

### Optional properties:

```
# The default summary for the ticket (For example:  BDS Summary)
jira.default.summary.combined=
# The default issue type (for example: Bug, Task, etc)
jira.default.issue.type=task

# To create a ticket for every single component that matches the trigger rule,
# set this to true
jira.combined.ticket=true

notifier.dry.run=false
```

## JIRA Integration Troubleshooting Tips:

- Using a browser, log into JIRA as the user specified in the jira.admin.name property, and attempt to perform
  the operations that the utility performs: 1. Create an issue on the JIRA project named on the utility
  command line. 2. Edit the description of that issue. It must be possible for that user to perform
  both of these operations.
 
- The log message "Update description failed, client response status: 400; reason: Bad Request...
   Full message: {"errorMessages":[],"errors":{"description":"Field 'description' cannot be set. It is not on the
   appropriate screen, or unknown."}}"
   indicates that the user specified in the jira.admin.name does not have Edit Issue permission (on the project,
   or globally). You can use the "Permission Helper" function in JIRA on the project's permission screen to check
   whether a user had Edit Issue permission for the project. In a typically-configured JIRA system, one way to
   give the user Edit Issue permission is to add the user to the jira-developers group.
   
- The log message "Update description failed, client response status: 404; reason: Not Found
Full message: <?xml version="1.0" encoding="UTF-8" standalone="yes"?><status><status-code>404</status-code><message>null for uri: http://bds00882.bds-ad.lc:8080//rest/api/2/issue/JC-1</message></status>" may indicate that the value of the configuration file property jira.url is either invalid, or includes a trailing "/" character.

## Known Issues

* In some cases, Pending IDs are not detected in the Protex project, causing the Pending ID trigger rule to fail to trigger when it should. The cause of this is not yet understood.
