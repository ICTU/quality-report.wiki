In order to see how a HQ report looks like, Run these docker commands in the root directory of the quality-report project:

`docker build -f example_report.Dockerfile -t hq_demo .`

`docker run -p 2015:2015 hq_demo`

and browse your localhost:2015.

The report you see is made with mocked responses for used metric sources. Analysis of docs/examples/quality_report/project_definition.py should give you more insight in how to configure your sources.