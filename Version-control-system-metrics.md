To make HQ report on version control system metrics the project needs to have a version control system metric source and the application or component domain objects need to have a metric source id.

First, create a version control system. HQ currently supports [[Git]] and [[Subversion]] as metric source for version control system metrics:

    GIT = metric_source.Git(url="http://www.gitlab.my.org/abc/abc.git", username="user", password="pass")

Add the version control system to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.VersionControlSystem: GIT})

And finally, tell HQ to use Git as metric source for the application or component domain object:

    APPLICATION = Application(
        ...
        metric_source_ids={Git: '.'})

The value of the metric source id is the path to check.
