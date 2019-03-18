[Accessibility](https://www.w3.org/standards/webdesign/accessibility) metric of HQ shows if there are breaches in providing equal opportunity to the people with diverse abilities to access the web application. As a metric source the output of the [axe](https://www.deque.com/axe/) (free) is used, transformed by [@ictu/axe-reports](https://github.com/ICTU/axe-reports).

In the project configuration file, the following has to be done:

    AXE = metric_source.AxeReport()

Add the report to the project:

    PROJECT = Project(
        ...
        metric_source.AxeReport: AXE,
        ...
    )}

Finally, add it to the application:

    QUALITY_REPORT = Application(
        ...
        metric_source_ids={
            ...
            AXE: 'http://my_project/axe_foder/axe_report.csv',
            ...
        })

Metric source id is url to the CSV report produced during automatic testing.

### How to produce accessibility report during automated testing with [@ictu/testx](https://www.npmjs.com/package/@ictu/testx)

to be written

