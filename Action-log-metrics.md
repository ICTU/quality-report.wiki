_New in release 2.12.0_

To make HQ report on the actuality of the action log of a project, the number of over due actions, and the number of stale actions, the project needs to have an action log metric source.

First, create an action log metric source. The action log metric sources supported are [[Trello|Trello]]:

    ACTION_BOARD = metric_source.TrelloBoard(
        appkey="<see Trello page on how to find the appkey>",
        token="<see Trello page on how to find the token>",
        object_id="<see Trello page on how to find the object id>"))

and [[Wekan|Wekan]] (_as of release 2.13.0_):

    ACTION_BOARD = metric_source.WekanBoard(
        url="http://wekan", username="username", password="password", 
        board_id="<see Wekan page on how to find the board id>"))

Second, add the action log to the project:

    PROJECT = Project(
        ...
        added_requirements={requirement.TrackActions},
        metric_sources={metric_source.ActionLog: ACTION_BOARD})

The action requirement needs to be added explicitly as it's an optional [[requirement|Requirements]].
 