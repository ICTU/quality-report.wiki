To make HQ report on system tests the project needs to have a system test report metric source and application or components need to have a metric source id.

First, create a system test report, for example:

    SYSTEM_TEST_REPORT = metric_source.JunitTestReport()

Other options are: `metric_source.TestNGTestReport`, `metric_source.JenkinsTestReport` (see [[Jenkins test report]]), `metric_source.UFTTestReport`, `metric_source.SonarTestReport`, `metric_source.BambooTestReport` (see [[Bamboo test report|Bamboo-test-report]]), and `metric_source.RobotFrameworkTestReport` (see [[Robot Framework test report|Robot-Framework-test-report]]).

Add the system test report to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.SystemTestReport: SYSTEM_TEST_REPORT})

And tell HQ how to find the system test report for a specific application or component:

    APPLICATION = Application(
        ...
        metric_source_ids={SYSTEM_TEST_REPORT: "url to test report or sonar key"})

Applications have the system test [[requirement|Requirements]] (called `requirement.ART`, Automated Regression Test, for historical reasons) by default. If you have a `Component` that has system tests, you need to explicitly give it the system tests requirement:

    COMPONENT = Component(
        ...
        added_requirements=[requirement.ART],
        metric_source_ids={SYSTEM_TEST_REPORT: "sonar key or url"})
