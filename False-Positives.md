Some Metrics, such as ZAP, support suppression of false positives directly from the Quality Report.

## Requirements

The following requirements must be met to support false positives:
* The False Positive API (fp-api) must be running.
* The Metric must support False Positives and have Unique Identifiers for details.
* * Currently only the ZAP Metric has support.
* Project definitions must provide the URL to the False Positive API when instanciating ZapReport.

## Example usage

For the ZAP Metric, when you click on the + sign, the detailed list with vulnerabilities will be expanded. The right column in this overviw now contains an input field and a button.

* To suppress an item: Enter a reason in the input field (Required) and press the button.
* To undo a suppression: Press the button.

When an item is suppressed it will not be part of the overall Metric counts. It will still be shown in the detailed list with vulnerabilities.
