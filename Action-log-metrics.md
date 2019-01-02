To make HQ report on the actuality of the action log of a project, the number of over due actions, and the number of stale actions, the project needs to have an action log metric source.

First, create an action log metric source. The action log metric sources supported are [[Trello]]:

    ACTION_BOARD = metric_source.TrelloBoard(
        appkey="<see Trello page on how to find the appkey>",
        token="<see Trello page on how to find the token>"))

[[Wekan]]:

    ACTION_BOARD = metric_source.WekanBoard(
        url="http://wekan", username="username", password="password")

[[Sharepoint Planner]]:

    ACTION_BOARD = metric_source.SharepointPlanner(
        url='https://tasks.office.com/whoever.onmicrosoft.com/nl-NL/',
        client_id='<Client ID>',
        client_secret='<ClientSecret>',
        refresh_token_location='refresh_token.json'
    )

and you can also base it on a certain [[Jira filter]]:

    ACTION_BOARD = metric_source.JiraActionList('https://jira.ictu-sd.nl/jira',
        username="username", password="password", field_name='custom_due_date' )

optional argument `field_name` has the default of `duedate`, but because of controversial default access policy, this field is rarely used for the purpose. If you denoted a custom date field as the due date, set it here as the `field_name`.

Second, add the action log to the project:

    PROJECT = Project(
        ...
        added_requirements={requirement.TrackActions},
        metric_sources={metric_source.ActionLog: ACTION_BOARD})

Third, add the metric source id (the board id of the [[Wekan]] board, the object id of the [[Trello]] board, the plan id of [[Sharepoint Planner]] or filter id of the [[Jira filter]]) to the domain object that has the track actions requirement:

    PROJECT = Project(
        ...
        metric_source_ids={ACTION_BOARD: "<see Wekan or Trello page on how to find the board or object id>"})

The action requirement needs to be added explicitly as it's an optional [[requirement|Requirements]].
 