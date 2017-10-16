To make HQ report on unit tests the project needs to have a unit test report metric source and the components need to have a metric source id.

First, create a unit test report, for example:

`UNIT_TEST_REPORT = metric_source.SonarTestReport('http://sonar.base.url:9000/')` or
`UNIT_TEST_REPORT = metric_source.JunitTestReport()`

Add the unit test report to the project:

`PROJECT = Project("Organization", name="Project", 
    metric_sources={metric_source.UnitTestReport: UNIT_TEST_REPORT})`

And tell HQ how to find the unit test report for a specific component:

`COMPONENT = Component(short_name="CO", name="Component", metric_source_ids={UNIT_TEST_REPORT: "sonar.id or url"})`
