To make HQ report on the actuality of the risk log of a project, the project needs to have a risk log metric source.

First, create a risk log metric source. The risk log metric sources supported are [[Trello]]:

    RISK_BOARD = metric_source.TrelloBoard(
        appkey="<see Trello page on how to find the appkey>",
        token="<see Trello page on how to find the token>"))

and [[Wekan]]:

    RISK_BOARD = metric_source.WekanBoard(
        url="http://wekan", username="username", password="password",
        board_id="<see Wekan page on how to find out the board id>")

Next, add the risk log to the project:

    PROJECT = Project(
        ...
        added_requirements={requirement.TrackRisks},
        metric_sources={metric_source.RiskLog: RISK_BOARD},
        metric_source_ids={RISK_BOARD: "<see Wekan or Trello page on how to find out the board or object id>"})

The risk requirement needs to be added explicitly as it's an optional [[requirement|Requirements]].
 