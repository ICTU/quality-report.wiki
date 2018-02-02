_Starting from HQ release 2.39.0:_

To make HQ report on unit test coverage the project needs to have a unit test coverage report metric source and components or applications need to have a metric source id.

First, create a unit test coverage report, for example:

    UNIT_TEST_COVERAGE_REPORT = metric_source.SonarCoverageReport("sonar url")

Other options are: `metric_source.NCover` and `metric_source.JaCoCo`.

Add the unit test coverage report to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.UnittestCoverageReport: UNIT_TEST_COVERAGE_REPORT})

And tell HQ how to find the unit test coverage report for a specific component or application:

    APPLICATION = Application(
        ...
        metric_source_ids={UNIT_TEST_COVERAGE_REPORT: "url to test coverage report or sonar key"})

Components have the system test coverage [[requirement|Requirements]] (called `requirement.UnitTestCoverage`) by default. If you have a `Application` with a unit test coverage report, you need to explicitly give it the unit test coverage requirement:

    APPLICATION = Application(
        ...
        added_requirements=[requirement.UnitTestCoverage],
        metric_source_ids={UNIT_TEST_COVERAGE_REPORT: "sonar key or url"})
