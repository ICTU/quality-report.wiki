To make HQ report on aggregated test coverage the project needs to have one or more test coverage report metric sources and applications or components need to have a metric source id.

First, create at a test coverage report that contains the aggregated test coverage, for example:

    AGGREGATED_TEST_COVERAGE_REPORT = metric_source.JaCoCo()

Other options are: `metric_source.NCover` and `metric_source.SonarCoverageReport`.

Add the test coverage report to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.AggregatedTestCoverageReport: AGGREGATED_TEST_COVERAGE_REPORT})

And tell HQ how to find the test coverage report for a specific application or component:

    APPLICATION = Application(
        ...
        added_requirements=[requirement.AggregatedTestCoverage],
        metric_source_ids={AGGREGATED_TEST_COVERAGE_REPORT: "url to test coverage report or sonar key"})

    COMPONENT = Component(
        ...
        added_requirements=[requirement.AggregatedTestCoverage],
        metric_source_ids={AGGREGATED_TEST_COVERAGE_REPORT: "url to test coverage report or sonar key"})

The aggregated test coverage [[requirement|Requirements]] is optional for both Applications and Components so that's why it's added explicitly above.


