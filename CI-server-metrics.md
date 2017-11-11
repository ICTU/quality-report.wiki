_New in release 2.11.0_

To make HQ report on Continuous Integration (CI) server metrics the project needs to have a CI server metric source and the environment domain objects need to have a metric source id.

First, create a CI server. The only CI server currently supported as metric source for CI metrics is [[Jenkins|Jenkins]]:

    JENKINS = metric_source.Jenkins('http://jenkins/')

Add the CI server to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.CIServer: JENKINS})

And finally, tell HQ to use Jenkins as metric source for the environment domain object:

    ENVIRONMENT = Environment(
        ...
        metric_source_ids={JENKINS: 'dummy'})

The value of the metric source id is irrelevant, as the CI metrics report on all the jobs in the CI server. 

Because the `Environment` domain object has `TrackCIJobs` as default requirement, HQ will measure the `FailingCIJobs` and `UnusedCIJobs` metrics.