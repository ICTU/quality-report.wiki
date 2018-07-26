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
        metric_source_ids={GIT: '.'})

The value of the metric source id is the path to check.

Above configuration will make HQ check the repository for branches that haven't been merged with the master (Git) or trunk (Subversion). To ignore certain branches, you can either pass a list of branches to ignore:

    COMPONENT = Component(
        ...
        metric_source_ids={SUBVERSION: "http://svn.my.org/path/to/component"},
        metric_options={
            metric.UnmergedBranches: dict(branches_to_ignore=["old-branch-we-want-to-keep", "spike"])})

Or pass a regular expression:

    COMPONENT = Component(
        ...
        metric_source_ids={GIT: 'src'},
        metric_options={
            metric.UnmergedBranches: dict(branches_to_ignore_re='origin/shelve-.*')})

As for other metrics, it's possible to change the default target values. For example, if you have a team that always has two branches (master and develop) and two developers that work on max two branches each, you could set the low_target to 6 and the target to 4:

    COMPONENT = Component(
        ...
        metric_options={
            metric.UnmergedBranches: dict(target=4, low_target=6)})
