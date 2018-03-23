To use Git as a metric source for [[version control system metrics|version-control-system-metrics]], create a Git instance and add it to the project:

    GIT = metric_source.Git(url='http://www.gitlab.my.org/abc/abc.git', username="user", password="pass")
    PROJECT = Project(
        ...
        metric_sources={metric_source.VersionControlSystem: GIT})
