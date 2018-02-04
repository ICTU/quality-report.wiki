SonarQube can be used as metric source for [[code quality metrics]], [[unit test metrics]], and [[unit test coverage metrics]].

First, create a SonarQube metric source and add it to the project:

    SONAR = metric_source.Sonar("http://sonar:9000/")

Next, tell HQ for which metric source types to use SonarQube:

    PROJECT = Project(
        ...
        metric_sources={
            metric_source.Sonar: SONAR,
            metric_source.UnitTestReport: SONAR,
            metric_source.UnittestCoverageReport: SONAR})

(We apologise for the inconsistent capitalisation of _unit test_).
    
And finally, for each component and application, tell HQ which key to use:

    COMPONENT = Component(
        ...
        metric_source_ids={SONAR: "key of component in Sonar"})
