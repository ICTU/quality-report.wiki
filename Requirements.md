How does HQ determine what to measure? That is driven by requirements. Domain objects have default requirements. For example, software components have the code quality requirement by default. This means that HQ will try to measure things like source code complexity, duplication, and programming rule violations by default. The Help page of each quality report created by HQ contains an overview of all the domain objects and their default and optional requirements. Also, it shows for each requirement which metrics will be measured by HQ.

When adding or removing requirements, don't forget to import the requirement package in your project definition:

    import requirement

### Adding optional requirements

Applications don't have the unit test requirement by default. If you want [[unit test metrics|Unit-test-metrics]] to be reported for an application, add the unit test requirement like this:

    APPLICATION = Application(
        ...
        added_requirements={requirement.UnitTests})

Of course, you'll need to [add a metric source for unit tests](Unit-test-metrics-and-metric-sources) as well.

### Removing default requirements

If a default requirement doesn't apply to a domain object, you can remove it:

    COMPONENT = Component(
       ...
       removed_requirements={requirement.CodeQuality})