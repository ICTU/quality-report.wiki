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
* [[Track bugs|Issue-tracker-metrics]]
* [[Track security bugs|Issue-tracker-metrics]]
* [[Track static security bugs|Issue-tracker-metrics]]
* TrackSecurityTestDate
* [[Track quality gate|Issue-tracker-metrics]]
* [[Track findings|Issue-tracker-metrics]]
* [[Track technical debt|Issue-tracker-metrics]]
* UserStoriesAndLTCs
* [[Track ready user stories|Issue-tracker-metrics]]
* [[Track security and performance risks|Issue-tracker-metrics]]
* [[Track user stories in progress|Issue-tracker-metrics]]
* [[Track duration of user stories|Issue-tracker-metrics]]
* [[Track manual logical test cases|Issue -tracker-metrics]]