To make HQ report on the actuality of the action log of a project, the number of over due actions, and the number of stale actions, the project needs to have an action log metric source.

First, create an action log metric source. The action log metric sources supported are [[Trello]]:

    ACTION_BOARD = metric_source.TrelloBoard(
        appkey="<see Trello page on how to find the appkey>",
        token="<see Trello page on how to find the token>"))

and [[Wekan]]:

    ACTION_BOARD = metric_source.WekanBoard(
        url="http://wekan", username="username", password="password")

Second, add the action log to the project:

    PROJECT = Project(
        ...
        added_requirements={requirement.TrackActions},
        metric_sources={metric_source.ActionLog: ACTION_BOARD})

Third, add the metric source id (the board id of the [[Wekan]] board or the object id of the [[Trello]] board) to the domain object that has the track actions requirement:

    PROJECT = Project(
        ...
        metric_source_ids={ACTION_BOARD: "<see Wekan or Trello page on how to find the board or object id>"})

The action requirement needs to be added explicitly as it's an optional [[requirement|Requirements]].
 