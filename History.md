Every time HQ runs, it updates a history file. The history file is read the next run and used to create the spark line trend graphs for each metric and the long term trend graphs on the trend tab.

To configure the history, create an instance of the `CompactHistory` metric source with a path to the history file:

     HISTORY = metric_source.CompactHistory("history/history.json")

And add it to the project:

     PROJECT = Project(
         ...
         metric_sources={metric_source.History: HISTORY})

Note: `metric_source.History` is deprecated.