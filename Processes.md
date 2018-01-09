To add a process [[domain object|Domain-objects]] to the project, create it:

    PROCESS = Process(name="Scrum", short_name="SC")

And add it to the project:

    PROJECT.add_process(PROCESS)

As the process domain object doesn't have any [[requirements|Requirements]] by default, you need to add them:

    PROCESS = Process(
        name="Project management", short_name="PM",
        added_requirements=[requirement.TrackActions, requirement.TrackRisks])

The optional requirements of processes are:
* [[Track actions|Action-log-metrics]]
* [[Track risks|Risk-log-metrics]]
* TrackBugs
* TrackSecurityBugs
* TrackStaticSecurityBugs
* TrackSecurityTestDate
* TrackQualityGate
* TrackFindings
* TrackTechnicalDebt
* UserStoriesAndLTCs
* TrackReadyUS
* TrackSecurityAndPerformanceRisks
* TrackUserStoriesInProgress
* TrackDurationOfUserStories,
* TrackManualLTCs