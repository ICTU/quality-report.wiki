Welcome to the HQ documentation. We're currently working on moving documentation from our internal wiki to this public wiki.

## About HQ

HQ is a quality report generator. It produces quality reports about software development and maintenance projects. It aims to measure both product quality and process quality. HQ relies on other systems for its data. Think Git, SonarQube, Jenkins, Jira, etc.

How does HQ determine what to measure? [[Domain objects|Domain-objects]] have [[requirements|Requirements]] that determine what HQ will measure.

## Setting up a quality report

To set up a new quality report you need to create a [[project definition|Project-definition]] and an empty history file and then have HQ create a quality report using that project definition:

    mkdir project
    cd project
    curl -O https://raw.githubusercontent.com/ICTU/quality-report/master/docs/examples/simple/project_definition.py 
    touch history.json
    cd ..
    docker run --rm -u `id -u`:`id -g` -v /etc/localtime:/etc/localtime:ro -v `pwd`:/work -w /work ictu/quality-report --project project/project_definition.py --report report_dir

To view the report, start a webserver:

    cd report_dir && python3 -m http.server

And visit http://localhost:8000 to see the report.
 