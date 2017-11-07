1. Be sure to have installed all front end packages, by running the command:

C:\Projects\quality-report\frontend>`npm install`

1. Move back to quality-report folder and run the command to generate the report:

 C:\Projects\quality-report>
`python .\backend\quality_report.py --project docs\examples\quality_report --report .\docs\examples\your_report_example_folder`

1. Now move to the newly created report folder and serve it:

`cd docs\examples\report_x`
`python -m http.server`

1. Browse your report at http://localhost:8000