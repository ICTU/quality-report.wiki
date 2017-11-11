_New in release 2.14.0_

To make HQ report on number of bugs, security bugs and/or security bugs from static analysis tools, the project needs to have metric sources for each type of bug tracker.

First, create a bug tracker metric source. The only bug tracker metric source currently supported is a [[Jira filter|Jira-filter]]:

    BUG_TRACKER = metric_source.JiraFilter("http://jira/", username="user", password="pass")
    SECURITY_BUG_TRACKER = metric_source.JiraFilter("http://jira/", username="user", password="pass")
    STATIC_SECURITY_ANALYSIS_BUG_TRACKER = metric_source.JiraFilter("http://jira/", username="user", password="pass")

Second, add the bug tracker(s) to the project:

    PROJECT = Project(
        ...
        metric_sources={
            metric_source.BugTracker: BUG_TRACKER,
            metric_source.SecurityBugTracker: SECURITY_BUG_TRACKER,
            metric_source.StaticSecurityBugTracker: STATIC_SECURITY_ANALYSIS_BUG_TRACKER})

And finally, tell HQ which [[domain object|Domain-objects]] to add the bug metric to. This can be the `Project`:

    PROJECT = Project(
        ...
        added_requirements={
            requirement.TrackSecurityBugs, 
            requirement.TrackStaticSecurityBugs},
        metric_source_ids={
            SECURITY_BUG_TRACKER: '<Jira filter id>', 
            STATIC_SECURITY_ANALYSIS_BUG_TRACKER: '<Jira filter id>'})

Or an `Application` or `Component`:

    APPLICATION = Application(
        ...
        added_requirements={requirement.TrackBugs},
        metric_source_ids={BUG_TRACKER: '<Jira filter id>'})

The bug track requirements need to be added explicitly as they are optional [[requirement|Requirements]].
 