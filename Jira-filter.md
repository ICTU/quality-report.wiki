Jira filter can be used as a metric source for [[issue tracker metrics|Issue-tracker-metrics]]. There are two possibilities:

1. Create a filter in Jira and save it. Note the `filter id` in the resulting url, for example: `http://jira/issues/?filter=12345`, you need it below.
1. Use the filters `jql query` directly instead of `filter id`

Next, create a Jira filter instance and add it to the project:

    JIRA_BUG_TRACKER = metric_source.JiraFilter("http://jira/")
    PROJECT = Project(
        ...
        metric_sources={metrics_source.BugTracker: JIRA_BUG_TRACKER})

If credentials are needed to log into Jira, you can pass them when creating the metric source:

    JIRA_BUG_TRACKER = metric_source.JiraFilter("http://jira/", username="user", password="secret")

Tell HQ which [[domain object|Domain-objects]] to add the bug metric to and which filter to use:

    PROJECT = Project(
        ...
        metric_source_ids={JIRA_BUG_TRACKER: '<filter_id or jql_query>'})

example with `filter id`:

        metric_source_ids={JIRA_BUG_TRACKER: '1522'})

and with `jql query`:

        metric_source_ids={JIRA_BUG_TRACKER: 'project = "MyProject" AND type = Story AND status in (Open, Reopened) AND "Story Points" is not EMPTY AND (Sprint in futureSprints() OR Sprint is EMPTY)'})

If it is used for summing values or counting issues that have a certain field empty, the field name needs to be passed when creating the filter:

    MANUAL_LOGICAL_TEST_CASES = metric_source.JiraFilter("http://jira/", field_name="customfield_10010")
    READY_USER_STORY_POINTS = metric_source.JiraFilter("http://jira/", field_name="customfield_100011")

Jira filter is implemented with a maximum of 1000 issues in the result set!