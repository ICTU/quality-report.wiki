Wekan can be used as metric source for [[action logs|Action-log-metrics]] and for [[risk logs|Risk-log-metrics]]. 

### Register with Wekan 

These steps have to be done once:

1. Go to your Wekan server and register a user with a `<username>` and a `<password>`.

### Find and configure board(s)

These steps have to be done for every board you want to use.

1. Create a board, if you have not done so before.
1. Navigate to the board.
1. The url in your browser has the form: `http://<url>/b/<board id>/<board title>`. Note the `<url>` and the `<board id>`.
1. Create a Wekan metric source in the project definition:  
   `WEKAN_BOARD = metric_source.WekanBoard(url="<url>", username="<username>", password="<password>"))`
1. Add the Wekan board to the project and pass the board id as metric source id:  
   `PROJECT = Project(..., metric_sources={metric_source.ActionLog: WEKAN_BOARD}, metric_source_ids={WEKAN_BOARD: "<board id>", added_requirements={requirement.TrackActions})`

### Ignoring lists

To ignore specific lists, for example because they contain completed actions, add the list names as follows:

    WEKAN_BOARD = metric_source.WekanBoard(
        url="<url>", username="<username>", password="<password>", lists_to_ignore=["Done", "Waiting"])
