Metric sources are domain objects that know how to retrieve data from other tools, such as SonarQube and Jira, as input for the metrics. Metric sources need to instantiated and then registered with the project:

    SONAR = metric_source.Sonar("http://sonar:9000/")
    PROJECT = Project(
       ...
       metric_sources={metric_source.Sonar: SONAR})
    
Or, you can register a metric source with the domain object that uses the metric source:

    COMPONENT = Component(
        ...
        metric_sources={metric_source.Sonar: SONAR},
        metric_source_ids={SONAR: "sonar key"})

In the latter case, the Sonar instance is not available as metric source for other components, so that use case mostly makes sense when a metric source provides data for one specific component or application.
