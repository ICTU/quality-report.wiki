To set up a new quality report you need to create a project definition and an empty history file and then have HQ create a quality report using that project definition:

    mkdir project
    cd project
    curl -O https://raw.githubusercontent.com/ICTU/quality-report/master/docs/examples/simple/project_definition.py 
    curl -O https://raw.githubusercontent.com/ICTU/quality-report/master/docs/examples/simple/history.json
    cd ..
    docker run --rm -u `id -u`:`id -g` -v /etc/localtime:/etc/localtime:ro -v `pwd`:/work -w /work ictu/quality-report --project project/project_definition.py --report report_dir

To view the report, start a webserver:

    cd report_dir && python3 -m http.server

And visit http://localhost:8000 to see the report.

### How to run HQ with a proxy

To configure a proxy, you can pass these parameters to docker run:

    docker run --rm --net=host -e "no_proxy=<domain>" -e "http_proxy=http://<proxy.domain>:<port>" -u `id -u`:`id -g` -v /etc/localtime:/etc/localtime:ro -v `pwd`:/work -w /work ictu/quality-report --project project/project_definition.py --report report_dir