_This metric and metric source depend on software and research done in the [GROS-project](https://www.ictu.nl/zoeken?keys=gros)._ 

To make HQ report on the predicted number of user story points, the project needs to have a user story points predictor metric source and the process domain object needs to have a metric source id.

First, create a predictor metric source. HQ currently supports the GROS analogy based estimation model as metric source for the predicted number of user story points that a team or project will finish in the current sprint:

    PREDICTOR = metric_source.GROSUserStoryPointsPredictor("http://prediction.gros.org/")

Add the predictor to the project:

    PROJECT = Project(
        ...
        metric_sources={metric_source.UserStoryPointsPredictor: PREDICTOR})

And finally, tell HQ to add the prediction metrics to the process and use the predictor as metric source:

    PROCESS = Scrum(
        ...
        added_requirements=[requirement.PredictUserStories],
        metric_source_ids={PREDICTOR: 'project name'})
