Wekan can be used as metric source for [[action logs|Action-log-metrics-and-metric-sources]] and for [[risk logs|Risk-log-metrics-and-metric-sources]]. 

### Register with Wekan 

These steps have to be done once:

1. Go to your Wekan server and register a user with a `<username>` and a `<password>`.

### Find and configure board(s)

These steps have to be done for every board you want to use.

1. Create a board, if you have not done so before.
1. Navigate to the board.
1. The url in your browser has the form: `http://<url>/b/<board id>/<board title>`. Note the `<url>` and the `<board id>`.
1. Now we have all the required information to create a Wekan metric source in the project definition:  
   `WEKAN_BOARD = metric_source.WekanBoard(url="<url>", username="<username>", password="<password>", board_id='<board id>'))`

