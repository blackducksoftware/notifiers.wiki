# Email Notifier

## System Requirements:

* Protex 7.0.0 or higher.
* An SMTP server.
* Java 7

## Usage:

* Linux: bin/EmailNotifier.sh
* Windows: bin\EmailNotifier.bat 

## Required command line arguments:

* -protexProjectName [name of your Protex project]
* -config [path of configuration file] See sample configuration file

## Optional command line arguments:

-template [absolute path of email template file] See sample template file.


## Summary

Email Notifier will read in the configuration file which should contain your Protex connection information and
SMTP details. 

### Email Template

The email template drives the content and is completely configurable to your liking
(default template will be used if none is provided), the list of available dynamically generated Protex variables
are listed within the email template header comment. If the specific pieces of content are omitted from the email
template, then *no work will be performed*, even if there are trigger rules.  

### Trigger Rules

Available Rules Include:  PENDING (more than zero), CONFLICTS (more than zero), NON_APPROVED (more than zero)
The email will only be *sent* if the trigger rules (see config file) are setup.  So if your template contains
a block for the pending, but your trigger rules are only for conflicts then you will not receive an email even
if total pending is greater than zero.


### For Email-based JIRA Integration

Automatic JIRA ticket creation via email can be achieved using this tool by setting up a mail handler within
the JIRA system and dedicating an email address.   
We  recommend using 'JEditor Rich HTML Mail Handler (create or comment)' add-on in order to preserve
the formatting and HTML of the email to make the ticket more readable.  

See:  https://confluence.atlassian.com/display/JIRA/Creating+Issues+and+Comments+from+Email


## Known Issues

* In some cases, Pending IDs are not detected in the Protex project, causing the Pending ID trigger rule to fail to trigger when it should. The cause of this is not yet understood.
