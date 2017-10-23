Trello can be used as metric source for [[action logs|Action-log-metrics-and-metric-sources]] and for [[risk logs|Risk-log-metrics-and-metric-sources]]. 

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

### Find board(s)

These steps have to be done for every board you want to use.

1. Create a board, if you have not done so before.
1. Go to https://trello.com/1/members/me/boards?fields=name for a list of names and object ids of your Trello boards. Find the Trello board you want to use and copy its object id.

### Create the Trello metric source in the project definition

Now we have all the required information to create a Trello metric source in the project definition:

    TRELLO_RISK_BOARD = metric_source.TrelloRiskBoard(
        appkey='<appkey>',
        token='<token>',
        object_id='<object id>'))

or

    TRELLO_ACTION_BOARD = metric_source.TrelloActionBoard(
        appkey='<appkey>',
        token='<token>',
        object_id='<object id>'))
