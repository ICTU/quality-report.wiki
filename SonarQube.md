SonarQube can be used as metric source for [[code quality metrics]], [[unit test metrics]], and [[unit test coverage metrics]].

## Configuring SonarQube

First, create a SonarQube metric source and add it to the project:

    SONAR = metric_source.Sonar("http://sonar:9000/")

Next, tell HQ for which metric source types to use SonarQube:

    PROJECT = Project(
        ...
        metric_sources={
            metric_source.Sonar: SONAR,
            metric_source.UnitTestReport: SONAR,
            metric_source.UnittestCoverageReport: SONAR})

(We apologise for the inconsistent capitalisation of _unit test_).
    
And finally, for each component and application, tell HQ which key to use:

    COMPONENT = Component(
        ...
        metric_source_ids={SONAR: "key of component in Sonar"})


If you are using Sonar 6.7 (or later) with Branch Analysis plug-in, and you registered your component with the branch name included in the key, in the form of `<name-space>:<component>:<branch>`, you should add a colon after the branch name in order the whole string to be considered as a component key. For example:

    outer-name-space:real-world-component:bug-123-fix-the-pipe:

## Quality profile requirements

Several of the HQ code quality metrics, such as the complexity of the source code and the number of parameters of methods, need specific rules to be activated in the SonarQube quality profiles. At the moment these are:

* Suppression rules: `squid:NoSonar`, `csharpsquid:S1309`, `squid:S1309`, `squid:S1310`, `squid:S1315`, `Pylint:I0011`, `Pylint:I0020`
* Complexity: `checkstyle:com.puppycrawl.tools.checkstyle.checks.metrics.CyclomaticComplexityCheck`, `pmd:CyclomaticComplexity`, `squid:MethodCyclomaticComplexity`, `csharpsquid:S1541`, `csharpsquid:FunctionComplexity`, `javascript:FunctionComplexity`, `Web:ComplexityCheck`, `python:FunctionComplexity`, `vbnet:S1541`, `tslint:cyclomatic-complexity`
* Long methods: `squid:S138`, `checkstyle:com.puppycrawl.tools.checkstyle.checks.metrics.JavaNCSSCheck`, `Pylint:R0915`, `Web:LongJavaScriptCheck`
* Many parameters: `checkstyle:com.puppycrawl.tools.checkstyle.checks.metrics.ParameterNumberCheck`, `pmd:ExcessiveParameterList`, `csharpsquid:S107`, `squid:S00107`, `javascript:ExcessiveParameterList`, `python:S107`
* Commented code: `csharpsquid:S125`, `csharpsquid:CommentedCode`, `squid:CommentedOutCodeLine`,  `javascript:CommentedCode`, `python:S125`, `Web:AvoidCommentedOutCodeCheck`