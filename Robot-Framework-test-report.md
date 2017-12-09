HQ can read Robot Framework test reports. 

To use it, create a Robot Framework test report:

    ROBOT_TEST_REPORT = metric_source.RobotFrameworkTestReport()

And add it to the project, either as [[unit test report|Unit-test-metrics]]:

    PROJECT = Project(
        ...
        metric_sources={metric_source.UnitTestReport: ROBOT_TEST_REPORT})

Or as system test report:

    PROJECT = Project(
        ...
        metric_sources={metric_source.SystemTestReport: ROBOT_TEST_REPORT})

If added as unit test report, HQ will use the Robot Framework test report as source for unit test metrics. If added as system test report, HQ will use it as source for system test metrics.

Finally, you need to tell HQ how to find the `output.xml` for each of the applications or components that have been tested with the Robot Framework:

    COMPONENT = Component(
        ...
        metric_source_ids={
            ROBOT_TEST_REPORT: "url to Robot Framework output.xml, e.g: http://jenkins/job/robot/robot.xml"})

HQ assumes there is a `report.html` along side the `output.xml` to redirect users to who want to investigate the source report.