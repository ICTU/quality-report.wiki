JiraBacklog implements Backlog interface, that is used by [logical test case metrics](https://x.x) and [user story metrics](https://x.x).

The simplest way of configuring this would be:

    BACKLOG = metric_source.JiraBacklog("https://my-jira.nl/jira/', "user_name", "pwd", "project", "Expected number of LTC's")

Where the first three parameters are jira url and credentials, the fourth is a jira project name and fifth is the name of a jira field where the expected number of logical test cases is stored.

Next, register it to the project as a backlog source:

    PROJECT = Project(
        ...
        metric_sources={metric_source.Backlog: BACKLOG})

Finally add it to the Application or component:

    QUALITY_REPORT= Application(
        ...
        metric_source_ids={BACKLOG: 'dummy'})





