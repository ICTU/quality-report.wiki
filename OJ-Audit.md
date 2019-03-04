HQ can read OJ Audit XML test reports. 

To use it, create a OJ Audit test report:

    OJAUDIT_REPORT = metric_source.OJAuditReport()

And add it to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.OJAuditReport: OJAUDIT_REPORT})

Next, you need to tell HQ to measure the OJ Audit violations (because it's not a default requirement) and which url(s) to use:

    APPLICATION = Application(
        ...
        added_requirements=[requirement.OJAuditViolations],
        metric_source_ids={
            OJAUDIT_REPORT: "http://server/path/ojaudit/ojaudit.xml"})

If multiple test reports need to be combined, use a list:

    APPLICATION = Application(
        ...
        added_requirements=[requirement.OJAuditViolations],
        metric_source_ids={
            OJAUDIT_REPORT: [
                "http://server/path1/ojaudit/ojaudit.xml", 
                "http://server/path2/ojaudit/ojaudit.xml"]})

HQ reads the XML version of the OJ Audit report, but links users to the HTML version of the report that it expects to be located at http://server/path/ojaudit/ojaudit.html if the XML url is http://server/path/ojaudit/ojaudit.xml. To change this, pass a regular expression and replacement to the OJAuditReport when creating it, for example:

    OJAUDIT_REPORT = metric_source.OJAuditReport(
        metric_source_url_re=r"ojaudit.xml$", metrics_source_url_repl="MyOJAuditReport.html")
       