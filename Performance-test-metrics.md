To make HQ report on performance tests the project needs to have a performance test report metric source and applications need to have a metric source id.

First, create a performance test report, for example for a load test:

    PERFORMANCE_LOAD_TEST_REPORT = metric_source.SilkPerformerPerformanceLoadTestReport(
        'http://jenkins/job/performance/HTML_Report/load_test_report.html')

For performance endurance and scalability tests you can use `SilkPerformerPerformanceEnduranceTestReport` and `SilkPerformerPerformanceScalabilityTestReport`, respectively.

Other options are `ICTULRKPerformance*Report` and `SpiritSplunkCSVPerformance*TestReport`, but these are organization specific performance reports (HQ will have a plugin mechanism for organization specific metric sources someday, hopefully).

Next, add the performance report(s) to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.PerformanceLoadTestReport: PERFORMANCE_LOAD_TEST_REPORT})

And finally, tell HQ which performance queries in the performance report apply to each application, using a regular expression:

    APPLICATION_A = Application(
        ...
        metric_source_ids={PERFORMANCE_LOAD_TEST_REPORT: 'ApplicationA_.*'})

If all queries in the performance report apply to the application, you can use the catch all `.*`-regular expression.

Applications have the `PerformanceLoad`- and `PerformanceEndurance`-requirements by default. If you need HQ to also report on the performance scalability, add the `PerformanceScalability` requirement to the relevant applications:

    APPLICATION = Application(
        ...
        added_requirements={requirement.PerformanceScalability})

Components have no performance requirements by default. If you need HQ to include performance metrics for components, add the relevant performance requirements as shown above.