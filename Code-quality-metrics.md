HQ currently only supports [[SonarQube]] as metric source for code quality metrics.

First, create a SonarQube metric source and add it to the project:

    SONAR = metric_source.Sonar("http://sonar:9000/")
    PROJECT = Project(
       ...
       metric_sources={metric_source.Sonar: SONAR})
    
Then, for each component and application, tell HQ which key to use:

    COMPONENT = Component(
        ...
        metric_source_ids={SONAR: "key of component in Sonar"})

