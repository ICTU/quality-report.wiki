_New in release 2.12.0_

To make HQ report on the actuality of the risk log of a project, the project needs to have a risk log metric source.

First, create a risk log metric source. The only risk log metric source currently supported is [[Trello|Trello]]:

    TRELLO_RISK_BOARD = metric_source.TrelloBoard(
        appkey='<see Trello page on how to find the appkey>',
        token='<see Trello page on how to find the token>',
        object_id='<see Trello page on how to find the object id>'))

Next, add the risk log to the project:

    PROJECT = Project(
        ...
        added_requirements={requirement.TrackRisks},
        metric_sources={metric_source.RiskLog: TRELLO_RISK_BOARD})

The risk requirement needs to be added explicitly as it's an optional [[requirement|Requirements]].
 