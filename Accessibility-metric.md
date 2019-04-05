[Accessibility](https://www.w3.org/standards/webdesign/accessibility) metric of HQ shows if there are breaches in providing equal opportunity to the people with diverse abilities to access the web application. As a metric source the output of the [axe](https://www.deque.com/axe/) (free) is used, transformed by [@ictu/axe-reports](https://github.com/ICTU/axe-reports).

In the project configuration file, the following has to be done:

    AXE = metric_source.AxeReport()

Credentials can be supplied as initialization parameters. For basic http authentication:

    AXE = metric_source.AxeReport(username='un', password='pwd')

or

    AXE = metric_source.AxeReport(authorization_token='eyJ0eXAiOi...')

in the case of bearer token authorization.

Then, add the report to the project:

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

### How to produce accessibility CSV report

#### Using [@ictu/testx](https://www.npmjs.com/package/@ictu/testx)

If @ictu/testx is used for ART, accessibility testing can be performed at the same time. Just be sure to:
* Use the version of @ictu/testx v2.12.3 or higher
* Add `analyze accessibility` to your tests.e.g.
>     - go to:
>         url: /page-to-analyze
>     - wait to appear:
>         el1: page-title
>     - analyze accessibility:

You will find your results in testresults/axe/accessibility-test-results.csv

#### Using selenium-webdriver directly

If you are not using testx, you can run your Axe analysis and produce CSV report using [@ictu/axe-reports](https://github.com/ICTU/axe-reports) package. Please, refer to the package help page for more info and examples.

