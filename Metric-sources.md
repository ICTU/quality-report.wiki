Metric sources are domain objects that know how to retrieve data from other tools, such as SonarQube and Jira, as input for the metrics. Metric sources need to instantiated and then registered with the project:


    LCOV = metric_source.LCOV()
    PROJECT = Project(
       ...
       metric_sources={metric_source.ARTCoverageReport: LCOV})
    
    ...
    APP = Application(
           ...
        metric_source_ids={LCOV: 'http://ltp.sourceforge.net/coverage/lcov/output/index.html'})

    PROJECT.add_product(APP)

where LCOV is concrete implementation of a metric source represented by abstract class ARTCoverageReport.
    
Alternatively, you can register a metric source with the domain object that uses the metric source:

    COMPONENT = Component(
        ...
        metric_sources={metric_source.Sonar: SONAR},
        metric_source_ids={SONAR: "sonar key"})

In the latter case, the Sonar instance is not available as metric source for other components, so that use case mostly makes sense when a metric source provides data for one specific component or application.

As a rule, metric source ids are source urls. Those urls are given in the report as clickable links that open the source in a new tab. However, sometimes the real source of data might be not interesting to the end user and we would like to provide a different url for the display purposes.

We do that by strictly defining "source" and "display" elements, where "source" will be used for data retrieval, while "display" will be given in the report as a metric source link". E.g.:

        metric_source_ids={
                OWASP_DEPENDENCY_REPORT: {
                        'source': 'http://owasp.dependency/report.xml',
                        'display': 'http://owasp.dependency/nicely/formatted/report.html',
                })

The most usual situation is that one metric has one metric source, but more than one source can be attached. For example, if there is more than one Trello board used by the team, their sum can be shown in the report by putting them in an metric source id array. E.g.:

        metric_source_ids={
                TRELLO_BOARD: ['5fe2344ae1', '63a2377eb1']
        }