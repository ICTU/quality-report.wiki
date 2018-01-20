Trello can be used as metric source for [[action logs|Action-log-metrics]] and for [[risk logs|Risk-log-metrics]]. 

The information below is based on https://developers.trello.com/docs/get-started.

### Register with Trello and authorize HQ

These steps have to be done once:

1. Go to https://trello.com/ and register as a user.
1. Log in and go to https://trello.com/1/appKey/generate to generate your application key.
1. Copy the application key.
1. Copy the url `https://trello.com/1/authorize?key=<application-key>&name=ICTU&expiration=never&response_type=token` and replace `<application-key>` with the application key you just copied. 
1. Navigate with your browser to the resulting URL.
1. Click 'Allow' in the appearing dialog to create an authorization token.
1. Copy the authorization token. 

Note: the authorization token has no expiration date. You can revoke authorization via the 'Settings' page of your Trello account. 

### Find and configure board(s)

These steps have to be done for every board you want to use.

1. Create a board, if you have not done so before.
1. Go to https://trello.com/1/members/me/boards?fields=name for a list of names and object ids of your Trello boards. Find the Trello board you want to use and copy its object id.
1. Create the metric source:  
   `TRELLO_BOARD = metric_source.TrelloBoard(appkey="<appkey>", token="<token>")`
1. And add it to the project, passing the board id as metric source id:  
   `PROJECT = Project(..., 
        metric_sources={metric_source.ActionLog: TRELLO_BOARD}, 
        metric_source_ids={TRELLO_BOARD: "<object id>"},
        added_requirements={requirement.TrackActions})`

### Ignoring lists

To ignore specific lists, for example because they contain completed actions, add the list names as follows:

    TRELLO_BOARD = metric_source.TrelloBoard(appkey="<appkey>", token="<token>", lists_to_ignore=["Done", "Waiting"])
