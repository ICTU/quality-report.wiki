To use Git as a metric source for [[version control system metrics|version-control-system-metrics]], create a Git instance and add it to the project:

    GIT = metric_source.Git(url='http://www.gitlab.my.org/abc/abc.git', username="user", password="pass")
    PROJECT = Project(
        ...
        metric_sources={metric_source.VersionControlSystem: GIT})

By default, HQ measures the number of unmerged branches with respect to the master branch. To use a different branch, pass it to the Git instance:

    GIT = metric_source.Git(url='http://www.gitlab.my.org/abc/abc.git', username="user", password="pass", branch="develop")

It's also possible to register multiple Git repositories with the project and use different repositories for different applications or components:

    GIT_FOO = metric_source.Git(url='http://www.gitlab.my.org/abc/foo.git', username="user", password="pass")
    GIT_BAR = metric_source.Git(url='http://www.gitlab.my.org/abc/bar.git', username="user", password="pass")

    PROJECT = Project(
        ...
        metric_sources={metric_source.VersionControlSystem: [GIT_FOO, GIT_BAR]})

    FOO_APP = Application(
        short_name='FOO', name='Foo Application',    
        metric_source_ids={
            ...
            GIT_FOO: '.'})

    BAR_APP = Application(
        short_name='BAR', name='Bar Application',    
        metric_source_ids={
            ...
            GIT_BAR: 'src/'})

By default, HQ uses a timeout of 120 seconds for actions like cloning a repository. If that's not sufficient you can increase the timeout when creating the Git metric source:

    GIT = metric_source.Git(url='http://www.gitlab.my.org/abc/abc.git', 
                            username="user", password="pass", timeout=600)  # 10 minute time out