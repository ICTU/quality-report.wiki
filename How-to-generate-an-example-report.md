* Be sure to have installed all front end packages, by running the command:
  > C:\Projects\quality-report\frontend> `npm install`
* Move back to quality-report folder and run the command to generate the report:
  > C:\Projects\quality-report>  `python .\backend\quality_report.py --project docs\examples\quality_report --report .\docs\examples\your_report_folder`

The complete list of quality_report.py command line parameters:

| Parameter | Default | Explanation |
--- | --- | ---
| project || folder with project definition file or filename of the project definition file (the history file is assumed to be in the same folder as the project definition file) |
| report || folder to write the HTML report in |
| failure-exit-code || return exit code 2 when the report needs direct action, i.e. any metric is red or missing |
| log | WARNING | log level |
| frontend | yes | do the front-end files have to be generated also |
| version || gives current version of HQ |

* Now move to the newly created report folder and serve it:

  `cd docs\examples\your_report_folder`

  `python3 -m http.server`
* Browse your report at http://localhost:8000