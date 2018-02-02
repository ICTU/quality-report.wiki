To make HQ report on system test coverage the project needs to have a system test coverage report metric source and applications or components need to have a metric source id.

First, create a system test coverage report, for example:

    SYSTEM_TEST_COVERAGE_REPORT = metric_source.JaCoCo()

Other options are: `metric_source.NCover` and `metric_source.SonarCoverageReport`.

Add the system test coverage report to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.ARTCoverageReport: SYSTEM_TEST_COVERAGE_REPORT})

And tell HQ how to find the system test coverage report for a specific application or component:

    APPLICATION = Application(
        ...
        metric_source_ids={SYSTEM_TEST_COVERAGE_REPORT: "url to test coverage report or sonar key"})

Applications have the system test coverage [[requirement|Requirements]] (called `requirement.ARTCoverage`, Automated Regression Test coverage, for historical reasons) by default. If you have a `Component` with a system test coverage report, you need to explicitly give it the system test coverage requirement:

    COMPONENT = Component(
        ...
        added_requirements=[requirement.ARTCoverage],
        metric_source_ids={SYSTEM_TEST_COVERAGE_REPORT: "sonar key or url"})
