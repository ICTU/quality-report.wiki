To use a Jira filter as a metric source for [[issue tracker metrics|Issue-tracker-metrics]], first create a filter in Jira and save it. Note the `filter id` in the resulting url, for example: `http://jira/issues/?filter=12345`, you need it below.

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
        metric_source_ids={JIRA_BUG_TRACKER: '<filter id>'})

If the Jira filter is used for summing values or counting issues that have a certain field empty, the field name needs to passed when creating the filter:

    MANUAL_LOGICAL_TEST_CASES = metric_source.JiraFilter("http://jira/", field_name="customfield_10010")
    READY_USER_STORY_POINTS = metric_source.JiraFilter("http://jira/", field_name="customfield_100011")

Jira filter is implemented with maximum of 1000 issues in the result set.