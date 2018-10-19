There are several ways to adapt the metrics to your needs:
* The target values of the metrics can be changed.
* If the metric target value is not met and this can't be fixed in the short run, the deviation can be accepted as technical debt. 
* Comments can be added to individual metrics.

### Change target value

If the default target value of a metric is not right for your project, it can be changed as follows:

    PRODUCT = Product(
        metric_options={ 
            metric.ARTStatementCoverage: dict(target=90, low_target=85)})

The `target` value is when the metric turns yellow and the `low_target` when it turns red.

A comment will be added to the metric in the report to indicate the default target has been adapted.

### Accept technical debt

To accept a deviation as technical debt, add a `TechnicalDebtTarget` to the metric options:

    PRODUCT = Product(
        metric_options={ 
            metric.ARTStatementCoverage: dict(
                debt_target=domain.TechnicalDebtTarget(60, explanation="We're not quite there yet."))})

This will accept values between 60% and 80% (the default target) as technical debt and color the metric grey in the report. As soon as the value meets the target of 80%, the metric will become green. If the actual coverage drops below 60%, the metric will be red in the report.

### Pay back technical debt

To capture a plan for paying back the technical debt, you can use the `DynamicTechnicalDebtTarget` class:

    PRODUCT = Product(
        metric_options={ 
            metric.ARTStatementCoverage: dict(
                debt_target=DynamicTechnicalDebtTarget(
                    42, datetime.datetime(2018, 4, 1),  # Start value and date
                    80, datetime.datetime(2018, 6, 30),  # Target value and date
                    explanation="Agreed with product owner to increase coverage to 80% before end of Q2."))})

Don't forget to import the datetime package at the top of your project definition:

    import datetime

### Add comments

To add comments to a metric simply add it to the metric options:

    PRODUCT = Product(
        metric_options={
            metric.UnmergedBranches: dict(comment="This comment will be displayed with the unmerged branches metric.")})