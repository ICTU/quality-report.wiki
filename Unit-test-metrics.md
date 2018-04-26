To make HQ report on unit tests the project needs to have a unit test report metric source and components need to have a metric source id.

First, create a unit test report metric source, for example:

    UNIT_TEST_REPORT = metric_source.Sonar("http://sonar.base.url:9000/")

or

    UNIT_TEST_REPORT = metric_source.JunitTestReport()

Other options are: `metric_source.TestNGTestReport`, `metric_source.JenkinsTestReport` (see [[Jenkins test report]]), `metric_source.UFTTestReport`, `metric_source.BambooTestReport` (see [[Bamboo test report|Bamboo-test-report]]), and `metric_source.RobotFrameworkTestReport` (see [[Robot Framework test report|Robot-Framework-test-report]]).

Add the unit test report to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.UnitTestReport: UNIT_TEST_REPORT})

And tell HQ how to find the unit test report for a specific component:

    COMPONENT = Component(
        ...
        metric_source_ids={UNIT_TEST_REPORT: "url to test report or sonar key"})

Components have the unit test [[requirement|Requirements]] by default. If you have an `Application` that has unit tests, you need to explicitly give it the unit tests requirement:

    APPLICATION = Application(
        ...
        added_requirements={requirement.UnitTests},
        metric_source_ids={UNIT_TEST_REPORT: "sonar key or url"})
