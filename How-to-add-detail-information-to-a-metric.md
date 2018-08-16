Detailed information of a metric is basically organized as a table. The table rows are items provided by metric source. Those items are used to calculate the metric value in the first place. For example, if we talk about average days user stories were in progress, the metric source items are individual stories with begin progress/end progress dates.

What do we have to provide to a metric in order to display detailed information?

### Headers

The metric has to have defined a dictionary `extra_info_headers`, for example:

`extra_info_headers = {"col1": "Job name", "col2": "Delay (in days)"}`

That will say that detailed information in the report will show a table with two columns, having "Job name" and "Delay (in days)" as column headers. The corresponding report data for the table will be written in `metrics.json` file under `extra_info` tag, as `col1` and `col2` tags.

### Rows

Usually, the first column of the detail table contains links, that can provide detailed information about particular issues. The concrete metric should override `def extra_info_rows() -> List` of a Metric class to provide a list of items, containing the links and other relevant data.

It should have the following form:

>     def extra_info_rows(self) -> list(<item_structure>):
>         return self._metric_source.<metric_source_function_providing_items>()

In the concrete case for FailingCIJobs metric it looks like this:

>     def extra_info_rows(self) -> list((str, str, str)):
>         return self._metric_source.failing_jobs_url()

So, the function `failing_jobs_url` returns a list of tuples, each of them containing three strings.

### Data

One row of data is just a tuple that matches columns by position. An element of the tuple can be a string, which will be presented literary in the table cell:

>     "my string" -> my string

a link object in the form of {"href": "<url>", "text": "<link text>"}

>     {"href": "http://url.eu", "text": "European URL"} ->
>                                     <a href="http://url.eu" target="_blank">European URL</a>

or an array, containing multiple string or link object elements, that will be placed in a single table cell separated by commas.

>     ["one", "another, "third"] -> one, another, third

### Transformation

The last part is a method that transforms items provided by a metric source to the `Extra_info` data format. That is done by overriding the `convert_item_to_extra_info`. The default behaviour just passes the item as is:

>     def convert_item_to_extra_info(item):
>         return item

Example of CI jobs transform function looks like this:

>     def convert_item_to_extra_info(item):
>         return ({"href": item[1], "text": item[0]}, item[2]) if item else None

It maps first two strings to a link object `{"href": <url>, "text": <link text>}`, so they will be presented in the table as link in the first column, while the third string comes as a simple data in the second column.

### Stylings

By applying special directives to the header, we can style row and columns of the detail table. For example:

`extra_info_headers = {"col1": "Job name", "col2": "Delay (in days)__detail-column-number"}`

will tell the front-end to apply a CSS style `.detail-column-number` to all cells of the second column. The column self will be shown with `Delay (in days)` as header, ignoring the substring starting with `__`.

Another possibility is formating certain rows. If we have this header dictionary:

`extra_info_headers = {"col1": "Job name", "col2": "Delay (in days)", "is_wrong": "_detail-row-red" }`

we actually pass three columns. The colum `is_wrong` should contain a calculated boolean value, which will be used by front-end to apply `.detail-row-red` CSS style to the rows where the column contains `True`. The column itself will be not shown, being the header text starts with a `_` character.

