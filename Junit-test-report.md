HQ can read Junit XML test reports. 

To use it, create a Junit test report:

    JUNIT_TEST_REPORT = metric_source.JunitTestReport()

And add it to the project, either as [[unit test report|Unit-test-metrics]]:

    PROJECT = Project(
        ...
        metric_sources={metric_source.UnitTestReport: JUNIT_TEST_REPORT})

Or as [[system test report|System test metrics]]:

    PROJECT = Project(
        ...
        metric_sources={metric_source.SystemTestReport: JUNIT_TEST_REPORT})

If added as unit test report, HQ will use the Junit test report as source for unit test metrics. If added as system test report, HQ will use it as source for system test metrics.

Finally, you need to tell HQ which url(s) to use:

    COMPONENT = Component(
        ...
        metric_source_ids={
            JUNIT_TEST_REPORT: "http://server/path/junit/junit.xml"})

If multiple test reports need to be combined, use a list:

    COMPONENT = Component(
        ...
        metric_source_ids={
            JUNIT_TEST_REPORT: [
                "http://server/path1/junit/junit.xml", 
                "http://server/path2/junit/junit.xml"]})

HQ reads the XML version of the Junit report, but links users to the HTML version of the report that it expects to be located at http://server/path/html/htmlReport.html if the XML url is http://server/path/junit/junit.xml. To change this, pass a regular expression and replacement to the JunitTestReport when creating it, for example:

    JUNIT_TEST_REPORT = metric_source.JunitTestReport(
        metric_source_url_re=r"junit/junit.xml$", metrics_source_url_repl="html/index.html")
       
