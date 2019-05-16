JiraBacklog implements Backlog interface, that is used by [logical test case metrics](https://github.com/ICTU/quality-report/wiki/Logical-test-case-metrics) and [user story metrics](https://github.com/ICTU/quality-report/wiki/User-story-metrics).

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

### Customization

The main idea of this metric source is to allow to the user a certain level of freedom in defining criteria. That freedom is limited by capabilities of jql. Basically, a user can define his own jql query for every aspect of backlog metrics.

For example, if we want to customize the metrics in a way that only user stories created in last eight weeks are counted, we can replace jql stored in JQL_CONFIG variable:

    metric_source.jira_backlog.JQL_CONFIG["nr_user_stories"]='project = "{project}" AND type = Story AND created >= -8w'




