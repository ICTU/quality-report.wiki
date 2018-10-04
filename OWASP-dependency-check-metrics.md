To make HQ report on OWASP dependency checker warnings the project needs to have a OWASP dependency checker report as metric source.

First, create a OWASP dependency checker report metric source. HQ currently supports reading the XML file that the dependency checker creates:
 
    OWASP_DEPENDENCY_REPORT = metric_source.OWASPDependencyXMLReport()

Optionally add credentials if necessary to access the report:

    OWASP_DEPENDENCY_REPORT = metric_source.OWASPDependencyXMLReport(username="user", password="password")

HQ also supports using the Jenkins OWASP dependency checker plugin:

    OWASP_DEPENDENCY_REPORT = metric_source.JenkinsOWASPDependencyReport("http://jenkins-base-url/")

Optionally add credentials if necessary to access Jenkins:

    OWASP_DEPENDENCY_REPORT = metric_source.JenkinsOWASPDependencyReport("http://jenkins-base-url/", 
        username="user", password="password")

Add the OWASP dependency checker report to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.OWASPDependencyReport: OWASP_DEPENDENCY_REPORT})

And finally, tell HQ to use Jenkins as metric source for the environment domain object:

    APPLICATION = Application(
        ...
        metric_source_ids={OWASP_DEPENDENCY_REPORT: 'url or job name'})

If OWASP_DEPENDENCY_REPORT is a JenkinsOWASPDependencyReport the metric source id is the name of the Jenkins job that creates the report. 

If OWASP_DEPENDENCY_REPORT is a OWASPDependencyXMLReport it's a url to the XML version of the report. HQ will assume the HTML version of the report has the same url, except for ".xml" being replaced with ".html".

Because the `Application` domain object has `OWASPDependencies` as default requirement, HQ will measure the `HighPriorityOWASPDependencyWarnings`, `NormalPriorityOWASPDependencyWarnings`, and `OWASPDependencyReportAge` metrics.

## TFS OWASP Dependency Check Metric
Configuring of OWASP report for TFS is a bit different:

     TFS_OWASP_DEPENDENCY_REPORT = metric_source.TfsOWASPDependencyXMLReport(`
          base_url='https://tfs.cloudapp.azure.com:8080',`
          organization='myorg', project='Space', definitions='2,3',`
          pat_token='ababacbacbul3bx6m3pnrafzkldmmn2jdbwtbkxlhopnq')`

* base_url - base url of the tfs server
* organization - registered organization
* project - project name
* definitions - comma separated list of build definition ids that come in the metric
* pat_token - personal access token, created in TFS

further, the same way:

     PROJECT = Project(
        ...
        metric_sources={metric_source.OWASPDependencyReport: TFS_OWASP_DEPENDENCY_REPORT})

     APPLICATION = Application(
        ...
        metric_source_ids={TFS_OWASP_DEPENDENCY_REPORT: 'display url'})

As metric source id, this metric takes url that will be exposed in the report as a reference link.

