HQ can read Jenkins test reports as published by the Jenkins Junit plugin. 

To use it, create a Jenkins test report:

    JENKINS_TEST_REPORT = metric_source.JenkinsTestReport(url="http://jenkins")

And add it to the project, either as [[unit test report|Unit-test-metrics]]:

    PROJECT = Project(
        ...
        metric_sources={metric_source.UnitTestReport: JENKINS_TEST_REPORT})

Or as [[system test report|System test metrics]]:

    PROJECT = Project(
        ...
        metric_sources={metric_source.SystemTestReport: JENKINS_TEST_REPORT})

If added as unit test report, HQ will use the Jenkins test report as source for unit test metrics. If added as system test report, HQ will use it as source for system test metrics.

Finally, you need to tell HQ which job(s) to use:

    COMPONENT = Component(
        ...
        metric_source_ids={
            JENKINS_TEST_REPORT: "job_name"})

If multiple test reports need to be combined, use a list:

    COMPONENT = Component(
        ...
        metric_source_ids={
            JENKINS_TEST_REPORT: ["testjob1", "testjob2", "testjob3]})

Because the job names are interpreted as regular expressions, the previous list of names can also be written as:

    COMPONENT = Component(
        ...
        metric_source_ids={
            JENKINS_TEST_REPORT: "testjob[123]"})

To prevent HQ from matching too many jobs use the `$`-symbol to indicate the end of the job name: `testjob` will match both `testjob` and `testjob-version2`, but `testjob$` only matches `testjob`.

If you're using build pipelines, specify which branch to use as follows:

    COMPONENT = Component(
        ...
        metric_source_ids={
            JENKINS_TEST_REPORT: "component-pipeline/job/master"})

Regular expressions for build pipeline jobs are not supported.