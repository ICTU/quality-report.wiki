_New in release 2.10.2._

HQ can use the Bamboo API to read test data from Bamboo "plans" (the equivalent of "jobs" in Jenkins). 

To use it, create a Bamboo test report:

    BAMBOO_TEST_REPORT = metric_source.BambooTestReport()

And add it to the project, either as [[unit test report|Unit-test-metrics-and-metric-sources]]:

    PROJECT = Project(
        ...
        metric_sources={metric_source.UnitTestReport: BAMBOO_TEST_REPORT})

Or as system test report:

    PROJECT = Project(
        ...
        metric_sources={metric_source.SystemTestReport: BAMBOO_TEST_REPORT})

If added as unit test report, HQ will use Bamboo as source for unit test metrics. If added as system test report, HQ will use Bamboo as source for system test metrics.

Finally, you need to tell HQ how to find the right plan for each of the applications or components that have tests in Bamboo:

    COMPONENT = Component(
        ...
        metric_source_ids={
            BAMBOO_TEST_REPORT: "url to Bamboo plan REST API, e.g: http://bamboo/rest/api/latest/result/PLAN/latest"})
