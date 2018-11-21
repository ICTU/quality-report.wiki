
Sharepoint Planner

### Register OAuth App in Azure AD Services

You can follow these steps:

https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-v1-add-azure-ad-app
https://docs.microsoft.com/en-us/azure/active-directory/develop/consent-framework

or these:

http://codematters.tech/getting-access-token-for-microsoft-graph-using-oauth-rest-api/

with special attention to "Registering OAuth App" and "Configuring App Permission".

When you create the application, be sure to note the following:

* Your Organization ID - ask your Azure your admin
* Client ID (i.e. Application ID) - will be generated when you create the app
* ClientSecret - on Keys section enter key name ClientSecret and generate it

When configuring permissions, be sure to have those:

* Windows Azure Active Directory -> Delegated Permissions -> "Sign in and read user profile" - should be already checked
* MS Graph -> Delegated Permissions -> "Read all groups" and "Read and write all groups" - you should check these. You will also need Admin's Consent to be able to use them really.

Further, enter "Reply URL". It has to be set to: http://localhost:5005/login/authorized, if you are using refresh_token_generator.py to initially generate refresh token. If you use some other tool, like Postman, for example, this shuld have some other value (e.g. https://www.getpostman.com/oauth2/callback, for use Postman).

### Generate Initial Refresh Token

1) Go to the quality-report root folder
1) Ensure environment variable PYTHONPATH contains ./backend directory
1) Run python .\refresh_token_generator\refresh_token_generator.py
1) Open your browser and go to http://localhost:5005
1) fill in "Organization ID", "Client ID" and "ClientSecret" and follow further the instrucions

Your token should be ready to be used.

### Configure Your Sharepoint Metric Source

Configure metric source like:

> SHAREPOINT_PLANNER = metric_source.SharepointPlanner(url='https://tasks.office.com/ictubeheer.onmicrosoft.com/nl-NL/',
>                                                    client_id='<Client ID>',
>                                                    client_secret='<ClientSecret>',
>                                                    refresh_token_location='refresh_token.json')


> PROJECT = Project('Organization name', name='Quality Report',
>                   metric_sources={
>                       ...
>                       metric_source.ActionLog: SHAREPOINT_PLANNER,
>                       ...
>                   },
>                   metric_source_ids={
>                       ...
>                       SHAREPOINT_PLANNER: ['<Plan1 Id>', '<Plan2 Id>'],
>                       ...
>                   },

