_New in release 2.11.0_

To use Jenkins as a metric source for [[CI server metrics|CI-server-metrics-and-metric-sources]], create a Jenkins instance and add it to the project:

    JENKINS = metric_source.Jenkins("http://jenkins/")
    PROJECT = Project(
        ...
        metric_sources={metrics_source.CIServer: JENKINS})

If credentials are needed to log into Jenkins, you can pass them when creating the metric source:

    JENKINS = metric_source.Jenkins("http://jenkins/", username="user", password="secret")

To have the Jenkins metric source look at a subset of the jobs in the Jenkins server, you can pass a regular expression:

    JENKINS = metric_source.Jenkins("http://jenkins/", job_re="^Prefix.*")
