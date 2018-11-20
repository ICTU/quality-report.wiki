Metrics all have two target values that determine the status of the metric: if the target value is met, the metric is green. If the target value is not met, the metric turns yellow. If the low target is not met either, the metric turns red to indicate that immediate action is required.

In addition to these three basic states, most metrics also have a "perfect" score where no improvement is possible anymore. In those cases, the metric turns a brighter green. For example, if the test coverage of a component is 100% or the number of security warnings is zero. 

If HQ can't reach the metric's metric source, or no metric source has been configured for the metric, the metric is white.

Finally, if the metric doesn't meet its target value but this has been accepted as technical debt, the metric is grey.

The target values and technical debt can be configured through the [[metric options|metric-options]].
