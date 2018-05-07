To make HQ report on number of bugs, security bugs, security bugs from static analysis tools, open findings, technical debt issues, quality gates, ready user story points, and/or manual logical test cases, the project needs to have metric sources for each type of issue tracker.

First, create an issue tracker metric source. The only issue tracker metric source currently supported is a [[Jira filter|Jira-filter]]:

    BUG_TRACKER = metric_source.JiraFilter("http://jira/")
    SECURITY_BUG_TRACKER = metric_source.JiraFilter("http://jira/")
    STATIC_SECURITY_ANALYSIS_BUG_TRACKER = metric_source.JiraFilter("http://jira/")
    OPEN_FINDINGS = metric_source.JiraFilter("http://jira/")
    TECHNICAL_DEBT_ISSUES = metric_source.JiraFilter("http://jira/")
    QUALITY_GATE = metric_source.JiraFilter("http://jira/")
    READY_USER_STORY_POINTS = metric_source.JiraFilter("http://jira/", field_name="customfield_10002")
    MANUAL_LOGICAL_TEST_CASE_TRACKER = metric_source.JiraFilter("http://jira/", field_name="customfield_10003")
    USER_STORIES_IN_PROGRESS_TRACKER = metric_source.JiraFilter('https://jira.myorg.nl/jira')
    USER_STORIES_DURATION_TRACKER = metric_source.JiraFilter('https://jira.myorg.nl/jira')

Second, the metric source reads a filter in Jira that you need to create. For example, for the ready user story points tracker, the query could look as follows: 

    project = "<project name>" AND type = Story AND status in (Open, Reopened) AND ("Story Points" is not EMPTY) AND (Sprint in futureSprints() OR Sprint is EMPTY)

Third, add the issue tracker(s) to the project:

    PROJECT = Project(
        ...
        metric_sources={
            metric_source.BugTracker: BUG_TRACKER,
            metric_source.SecurityBugTracker: SECURITY_BUG_TRACKER,
            metric_source.StaticSecurityBugTracker: STATIC_SECURITY_ANALYSIS_BUG_TRACKER,
            metric_source.FindingTracker: OPEN_FINDINGS,
            metric_source.TechnicalDebtTracker: TECHNICAL_DEBT_ISSUES,
            metric_source.QualityGateTracker: QUALITY_GATE,
            metric_source.ReadyUserStoryPointsTracker: READY_USER_STORY_POINTS,
            metric_source.UserStoriesInProgressTracker: USER_STORIES_IN_PROGRESS_TRACKER,
            metric_source.UserStoriesDurationTracker: USER_STORIES_DURATION_TRACKER,
            metric_source.ManualLogicalTestCaseTracker: MANUAL_LOGICAL_TEST_CASE_TRACKER})

And finally, tell HQ which [[domain object|Domain-objects]] to add the issue metric(s) to. This can be the `Project`:

    PROJECT = Project(
        ...
        added_requirements=[
            requirement.TrackSecurityBugs, 
            requirement.TrackStaticSecurityBugs,
            requirement.TrackFindings,
            requirement.TrackReadyUS,
            requirement.TrackManualLTCs],
        metric_source_ids={
            SECURITY_BUG_TRACKER: "<Jira filter id>", 
            STATIC_SECURITY_ANALYSIS_BUG_TRACKER: "<Jira filter id>",
            USER_STORIES_IN_PROGRESS_TRACKER: "<Jira filter id>",
            USER_STORIES_DURATION_TRACKER: "<Jira filter id>",
            OPEN_FINDINGS: "<Jira filter id>",
            READY_USER_STORY_POINTS: "<Jira filter id>",
            MANUAL_LOGICAL_TEST_CASE_TRACKER: "<Jira filter id>"})

Or an `Application` or `Component`:

    APPLICATION = Application(
        ...
        added_requirements=[
             requirement.TrackBugs,
             requirement.TrackTechnicalDebt,
             requirement.TrackQualityGate],
        metric_source_ids={
            BUG_TRACKER: "<Jira filter id>",
            TECHNICAL_DEBT_ISSUES: "<Jira filter id>",
            QUALITY_GATE: "<Jira filter id>"})

The issue track requirements need to be added explicitly as they are optional [[requirements|Requirements]].