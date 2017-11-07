* Be sure to have installed all front end packages, by running the command:
  > C:\Projects\quality-report\frontend> `npm install`
* Move back to quality-report folder and run the command to generate the report:
  > C:\Projects\quality-report>

  `python .\backend\quality_report.py --project docs\examples\quality_report --report .\docs\examples\your_report_folder`
* Now move to the newly created report folder and serve it:

  `cd docs\examples\your_report_folder`

  `python -m http.server`
* Browse your report at http://localhost:8000