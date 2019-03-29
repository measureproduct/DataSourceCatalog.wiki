## Business Application

**The Business Application is the simplest way to collect, visualise and analyse data in Measure Platform. An application addresses a specific functional domain or Tool and allow to automatically collect data from this source and provide a pre-configured dashboard which allow to consult this data.**

**[SVNRepository](SVNRepository)** :Monitoring of an SVN repository including commits traking

**[SonarQubeApplication](SonarQubeApplication)** :Monitoring of a SonarQube version 6.7 LTS including : Bug Vulnerabilities, Code Smells, Coverage and Duplications

**[HawkModelioUMLDesign](HawkModelioUMLDesign)** :HawkModelioUMLDesign : UML metrics measured by Hawk on Modelio Model

**[TestApplication](TestApplication)** :Test Measurement Application : Simple example of Measurement Application

**[GitHubRepository](GitHubRepository)** :Monitoring of a GitHub repository including commits supervision and issue traking

## Metrics

**A Metrics is a small connector allow to collect measurements. A Measure can be Direct (Collect of measurement in physical world), a Proxy (Ensure communication between a Measurement Tool and the Platform) or Derived Measure (Measure calculated by the aggregation of existing Measures).**


## Platform Testing
**[RandomSum](RandomSum)** : Test Measure : Simple example of Collective Measure

**[RandomBinary](RandomBinary)** : Test Measure : Simple example of Binary Measure

**[Random](Random)** : Test Measure : Simple example of Direct Measure


## Mantis
**[MantisIssueSeverity](MantisIssueSeverity)** : Calculate the actual number of opened issues (by severity
		of project from Mantis Bug Tracker tool.

**[MantisIssueData](MantisIssueData)** : Return all available data rested to issues frome a
		specified date of a Mantis Bug Tracker

**[MantisIssueCount](MantisIssueCount)** : Calculate the actual number of issues (by status) of
		project from Mantis Bug Tracker tool.
	

## SVN
**[SVNRepositoryStatus](SVNRepositoryStatus)** : Retrieve general informations related to an SVN Repository (Size,Number of files,revision informations,..).

**[DailySVNCommitCount](DailySVNCommitCount)** : Retrive daily number of  commit form an SVN repository.

**[SVNCommitTracker](SVNCommitTracker)** : Retrive commit informations ( Author, Message and Date)  form an SVN repository. All commit from the last exection date of the measure are returned.

## SonarQube V6.7
**[SonarQubeNewUncoveredLines-V6](SonarQubeNewUncoveredLines-V6)** : Generic SonarQube 6 Uncovered Lines on New Code. Provide the number of new / updated lines of source code which are not covered by unit tests. 

**[SonarQubeInfoViolations-V6](SonarQubeInfoViolations-V6)** : Generic SonarQube 6 Info Violations. Provide the Number of issues with severity info, severity being blocker, critical, major, minor or info. 

**[SonarQubeNewSqaleDebtRatio-V6](SonarQubeNewSqaleDebtRatio-V6)** : Generic SonarQube 6 New Sqale Debt Ratio. Provide the ratio between the cost to develop the code changed in the leak period and the cost of the issues linked to it. 

**[SonarQubeTestErrors-V6](SonarQubeTestErrors-V6)** : Generic SonarQube 6 Unit Test Errors. Provide the number of unit tests that have failed. 

**[SonarQubeMinorViolations-V6](SonarQubeMinorViolations-V6)** : Generic SonarQube 6 Minor Violations. Provide the Number of issues with severity minor, severity being blocker, critical, major, minor or info. 

**[SonarQubeTestSuccessDensity-V6](SonarQubeTestSuccessDensity-V6)** : Generic SonarQube 6 Unit Test Success Density (%). Test success density = (Unit tests - (Unit test errors + Unit test failures)) / Unit tests * 100. 

**[SonarQubeOpenIssues-V6](SonarQubeOpenIssues-V6)** : Generic SonarQube 6 Open Issues. Provide the number of issues whose status is Open. 

**[SonarQubeBranchCoverageHitsData-V6](SonarQubeBranchCoverageHitsData-V6)** : Generic SonarQube 6 Condition Coverage Hits. Provide the list of covered conditions. 

**[SonarQubeNewSecurityRemediationEffort-V6](SonarQubeNewSecurityRemediationEffort-V6)** : Generic SonarQube 6 Cognitive Complexity. Provide the Effort to fix all vulnerability issues on the code changed in the leak period. 

**[SonarQubeConfirmedIssues-V6](SonarQubeConfirmedIssues-V6)** : Generic SonarQube 6 Confirmed Issues. Provide the number of issues whose status is Confirmed. 

**[SonarQubeUncoveredLines-V6](SonarQubeUncoveredLines-V6)** : Generic SonarQube 6 Uncovered Lines. Provide the number of lines of code which are not covered by unit tests. 

**[SonarQubeSecurityRemediationEffort-V6](SonarQubeSecurityRemediationEffort-V6)** : Generic SonarQube 6 Security Remediation Effort. Provide the effort to fix all vulnerability issues. 

**[SonarQubeLinesToCover-V6](SonarQubeLinesToCover-V6)** : Generic SonarQube 6 Lines to Cover. Provide the number of lines of code which could be covered by unit tests (for example, blank lines or full comments lines are not considered as lines to cover). 

**[SonarQubeCommentLines-V6](SonarQubeCommentLines-V6)** : Generic SonarQube 6 Comment Lines. Provide the number of lines containing either comment or commented-out code. 

**[SonarQubeFalsePositiveIssues-V6](SonarQubeFalsePositiveIssues-V6)** : Generic SonarQube 6 False Positive Issues. Provide the number of false positive issues. 

**[SonarQubeComplexity-V6](SonarQubeComplexity-V6)** : Generic SonarQube 6 Complexity. It is the complexity calculated based on the number of paths through the code. 

**[SonarQubeNewUncoveredConditions-V6](SonarQubeNewUncoveredConditions-V6)** : Generic SonarQube 6 Uncovered Conditions on New Code. Provide the number of conditions which are not covered by unit tests on new / updated source code. 

**[SonarQubeCoverage-V6](SonarQubeCoverage-V6)** : Generic SonarQube 6 Coverage. It is a mix of line coverage and Condition coverage. Its goal is to provide an even more accurate answer to the following question: 'How much of the source code has been covered by the unit tests?'. 

**[SonarQubeNewBugs-V6](SonarQubeNewBugs-V6)** : Generic SonarQube 6 New Bugs. Provide the number of new bugs. 

**[SonarQubeDuplicatedBlocks-V6](SonarQubeDuplicatedBlocks-V6)** : Generic SonarQube 6 Duplicated Blocks. Provide the number of duplicated blocks of lines. 

**[SonarQubeFunctions-V6](SonarQubeFunctions-V6)** : Generic SonarQube 6 Methods. Provide the number of functions. Depending on the language, a function is either a function or a method or a paragraph. 

**[SonarQubeNewMajorViolations-V6](SonarQubeNewMajorViolations-V6)** : Generic SonarQube 6 New Major Violations. Provide the Number of new issues with severity major, severity being blocker, critical, major, minor or info. 

**[SonarQubeMajorViolations-V6](SonarQubeMajorViolations-V6)** : Generic SonarQube 6 Major Violations. Provide the Number of issues with severity major, severity being blocker, critical, major, minor or info. 

**[SonarQubeClasses-V6](SonarQubeClasses-V6)** : Generic SonarQube 6 Classes. Provide the Number of classes (including nested classes, interfaces, enums and annotations). 

**[SonarQubeDuplicatedLines-V6](SonarQubeDuplicatedLines-V6)** : Generic SonarQube 6 Duplicated Lines. Provide the number of lines involved in duplications. 

**[SonarQubeSqaleDebtRatio-V6](SonarQubeSqaleDebtRatio-V6)** : Generic SonarQube 6 Sqale Debt Ratio. Provide the Ratio between the cost to develop the software and the cost to fix it. 

**[SonarQubeNCLOC-V6](SonarQubeNCLOC-V6)** : Generic SonarQube 6 Lines of Code. Provide the number of physical lines that contain at least one character which is neither a whitespace nor a tabulation nor part of a comment. 

**[SonarQubeDirectories-V6](SonarQubeDirectories-V6)** : Generic SonarQube 6 Directories. Provide the number of directories. 

**[SonarQubeCognitiveComplexity-V6](SonarQubeCognitiveComplexity-V6)** : Generic SonarQube 6 Cognitive Complexity. It means how hard it is to understand the code's control flow. 

**[SonarQubeCoveredConditionsByLine-V6](SonarQubeCoveredConditionsByLine-V6)** : Generic SonarQube 6 Covered Conditions By Line. Provide the number of covered conditions by line. 

**[SonarQubeTestExecutionTime-V6](SonarQubeTestExecutionTime-V6)** : Generic SonarQube 6 Unit Tests Duration. Provide the Time required to execute all the unit tests. 

**[SonarQubeReliabilityRating-V6](SonarQubeReliabilityRating-V6)** : Generic SonarQube 6 Reliability Rating. Provide the reliability rating based on the severity of bugs. 

**[SonarQubeVulnerabilities-V6](SonarQubeVulnerabilities-V6)** : Generic SonarQube 6 Vulnerabilities. Provide the number of vulnerabilities. 

**[SonarQubeNewReliabilityRemediationEffort-V6](SonarQubeNewReliabilityRemediationEffort-V6)** : Generic SonarQube 6 Reliability Remediation Effort on new code. Provide the effort to fix all bug issues on the code changed in the leak period. 

**[SonarQubeCriticalViolations-V6](SonarQubeCriticalViolations-V6)** : Generic SonarQube 6 Critical Violations. Provide the Number of issues with severity critical, severity being blocker, critical, major, minor or info. 

**[SonarQubeNewViolations-V6](SonarQubeNewViolations-V6)** : Generic SonarQube 6 New Violations. Provide the Number of new issues. 

**[SonarQubeFiles-V6](SonarQubeFiles-V6)** : Generic SonarQube 6 Files. Provide the number of files. 

**[SonarQubeNewBranchCoverage-V6](SonarQubeNewBranchCoverage-V6)** : Generic SonarQube 6 Condition Coverage on New Code. On each new / updated line of source code containing some boolean expressions, the condition coverage simply answers the following question: 'Has each boolean expression been evaluated both to true and false?'. 

**[SonarQubeBugs-V6](SonarQubeBugs-V6)** : Generic SonarQube 6 Bugs. Provide the number of bugs. 

**[SonarQubeCommentLinesDensity-V6](SonarQubeCommentLinesDensity-V6)** : Generic SonarQube 6 Comment Lines Density. It's calculated based on the formula: Density of comment lines = Comment lines / (Lines of code + Comment lines) * 100. 

**[SonarQubeSkippedTests-V6](SonarQubeSkippedTests-V6)** : Generic SonarQube 6 Skipped Unit Tests. Provide the number of skipped unit tests. 

**[SonarQubeAlertStatus-V6](SonarQubeAlertStatus-V6)** : Generic SonarQube 6 Alert Status. Provide the state of the Quality Gate associated to your Project. Possible values are : ERROR, WARN, OK. 

**[SonarQubeSecurityRating-V6](SonarQubeSecurityRating-V6)** : Generic SonarQube 6 Security Rating. Provide the security rating based on the severity of vulnerability. 

**[SonarQubeUncoveredConditions-V6](SonarQubeUncoveredConditions-V6)** : Generic SonarQube 6 Uncovered Conditions. Provide the number of conditions which are not covered by unit tests. 

**[SonarQubeViolations-V6](SonarQubeViolations-V6)** : Generic SonarQube 6 Violations. Provide the Number of issues. 

**[SonarQubeNewCodeSmells-V6](SonarQubeNewCodeSmells-V6)** : Generic SonarQube 6 New Code Smells. Provide the number of new code smells. 

**[SonarQubeCoverageLineHitsData-V6](SonarQubeCoverageLineHitsData-V6)** : Generic SonarQube 6 Line Coverage Hits. Provide the list of covered lines. 

**[SonarQubeNewLineCoverage-V6](SonarQubeNewLineCoverage-V6)** : Generic SonarQube 6 Line Coverage on New Code. On a given line of code, New Line Coverage simply answers the following question: 'Has this new / updated line of source code been executed during the execution of the unit tests?'. 

**[SonarQubeDuplicatedLinesDensity-V6](SonarQubeDuplicatedLinesDensity-V6)** : Generic SonarQube 6 Duplicated Lines Density. It's calculated based on the Duplicated Lines divided on the number of Lines multiplied on 100. 

**[SonarQubeNewCriticalViolations-V6](SonarQubeNewCriticalViolations-V6)** : Generic SonarQube 6 New Critical Violations. Provide the Number of new issues with severity critical, severity being blocker, critical, major, minor or info. 

**[SonarQubeReopenedIssues-V6](SonarQubeReopenedIssues-V6)** : Generic SonarQube 6 Reopened Issues. Provide the number of issues whose status is Reopened. 

**[SonarQubeTests-V6](SonarQubeTests-V6)** : Generic SonarQube 6 Unit Tests. Provide the number of unit tests. 

**[SonarQubeMetricHistory-V6](SonarQubeMetricHistory-V6)** : Generic SonarQube 6 Historical Metric. Provide the list of selected SonarQube Metric  value since the from date. 

**[SonarQubeBranchCoverage-V6](SonarQubeBranchCoverage-V6)** : Generic SonarQube 6 Condition Coverage. On each line of code containing some boolean expressions, the condition coverage simply answers the following question: 'Has each boolean expression been evaluated both to true and false?'. 

**[SonarQubeNewInfoViolations-V6](SonarQubeNewInfoViolations-V6)** : Generic SonarQube 6 New Info Violations. Provide the Number of new issues with severity info, severity being blocker, critical, major, minor or info. 

**[SonarQubeReliabilityRemediationEffort-V6](SonarQubeReliabilityRemediationEffort-V6)** : Generic SonarQube 6 Reliability Remediation Effort	. Provide the effort to fix all bug issues. 

**[SonarQubeNewCoverage-V6](SonarQubeNewCoverage-V6)** : Generic SonarQube 6 Coverage on New Code. It is a mix of line coverage and Condition coverage. Its goal is to provide an even more accurate answer to the following question: 'How much of the new / updated source code has been covered by the unit tests?'. 

**[SonarQubeNewMinorViolations-V6](SonarQubeNewMinorViolations-V6)** : Generic SonarQube 6 New Minor Violations. Provide the Number of new issues with severity minor, severity being blocker, critical, major, minor or info. 

**[SonarQubeCodeSmells-V6](SonarQubeCodeSmells-V6)** : Generic SonarQube 6 Code Smells. Provide the number of code smells. 

**[SonarQubeNewVulnerabilities-V6](SonarQubeNewVulnerabilities-V6)** : Generic SonarQube 6 New Vulnerabilities. Provide the number of new vulnerabilities. 

**[SonarQubeSqaleIndex-V6](SonarQubeSqaleIndex-V6)** : Generic SonarQube 6 Sqale Index. Provide the effort to fix all maintainability issues. 

**[SonarQubeStatements-V6](SonarQubeStatements-V6)** : Generic SonarQube 6 Statements. Provide the number of statements. 

**[SonarQubeDuplicatedFiles-V6](SonarQubeDuplicatedFiles-V6)** : Generic SonarQube 6 Duplicated Files. Provide the Number of files involved in duplications. 

**[SonarQubeBlockerViolations-V6](SonarQubeBlockerViolations-V6)** : Generic SonarQube 6 Blocker Violations. Provide the Number of issues with severity blocker, severity being blocker, critical, major, minor or info. 

**[SonarQubeSqaleRating-V6](SonarQubeSqaleRating-V6)** : Generic SonarQube 6 Sqale Rating. Rating given to your project related to the value of your Technical Debt Ratio. 

**[SonarQubeNewTechnicalDebt-V6](SonarQubeNewTechnicalDebt-V6)** : Generic SonarQube 6 New Technical Debt. Provide the Technical Debt of new code. 

**[SonarQubeNewLinesToCover-V6](SonarQubeNewLinesToCover-V6)** : Generic SonarQube 6 Lines To Cover on New Code. Provide the number of new / updated lines of source code which could be covered by unit tests (for example, blank lines or full comments lines are not considered as lines to cover). 

**[SonarQubeProjects-V6](SonarQubeProjects-V6)** : Generic SonarQube 6 Projects. Provide the number of projects in a view. 

**[SonarQubeLines-V6](SonarQubeLines-V6)** : Generic SonarQube 6 Lines. Provide the number of physical lines (number of carriage returns). 

**[SonarQubeNewBlockerViolations-V6](SonarQubeNewBlockerViolations-V6)** : Generic SonarQube 6 New Blocker Violations. Provide the Number of new issues with severity blocker, severity being blocker, critical, major, minor or info. 

**[SonarQubeLineCoverage-V6](SonarQubeLineCoverage-V6)** : Generic SonarQube 6 Line Coverage. On a given line of code, Line Coverage simply answers the following question: 'Has this line of code been executed during the execution of the unit tests?'. 

**[SonarQubeTestFailures-V6](SonarQubeTestFailures-V6)** : Generic SonarQube 6 Unit Test Failures. Provide the number of unit tests that have failed with an unexpected exception. 

**[SonarQubeConditionsByLine-V6](SonarQubeConditionsByLine-V6)** : Generic SonarQube 6 Conditions By Line. Provide the number of conditions by line. 

## GitHub
**[GitHubOrganisation](GitHubOrganisation)** : General informations related to a GitHub Organisation

**[GitHubCommit](GitHubCommit)** : Retrive Commits informations ( Author, Message,Date , number of ligne added, number of ligne deleted , number of ligne changed))  form an GitHub repository. All commit from the last exection date of the measure are returned.

**[GitHubIssueStat](GitHubIssueStat)** : Provide the number of Open / Closed / Total issues in GitHub Repository.

**[GitHubIssue](GitHubIssue)** : Retrive informations related to issues if a GitHubRepository. All issues updated from the last exection date of the measure are returned.

**[DailyGithubCommitCount](DailyGithubCommitCount)** : daily number of  commit form an GitHub repository.

**[GitHubRepository](GitHubRepository)** : Retrieve general informations related to a GiHub Repository

## OpenProject
**[OpenProjectStatus](OpenProjectStatus)** : OpenProject: Provide information about selected Project general status

**[OpenProjectData](OpenProjectData)** : OpenProject: Provide information about Work Packages of
		selected Project

## Jenkins
**[JenkinsData](JenkinsData)** : Jenkins: Provide information about builds of the selected Jenkins Job

## Emit
**[EmitPowerMeasure](EmitPowerMeasure)** : Power in watt provided by EMIT powermeters.

**[EmitEnergyMeasure](EmitEnergyMeasure)** : Energy in joule (watt-per-second) computed from the EMIT power measures.

## Hawk
**[NumberofServicesperitem](NumberofServicesperitem)** :SPI, the number of services ports per item, is the ratio between the number of Services interfaces and the number of component items (including the component implementations) in the java Modelio model, or more formally : SPI = NCS / (NCI + NIM). It provides, allong with the SPC metric (number of services per components), hints about the granularity of the modelled architecture.

**[NumberofComponentitemsandImplementation](NumberofComponentitemsandImplementation)** :Sum of Number of Component Items and Number of Component Implementations

**[NumberofItemspercomponent](NumberofItemspercomponent)** :IPC, the number of items per component, is the ratio between the number of component items (including the component implementations) and the number of component implementations. Formally : IPC = (NCI + NIM) / NIM. It is close to 1 when the component implementations are mostly monolithic and has bigger values when the component is segmented into several items.

**[NumberofParametersperitem](NumberofParametersperitem)** :PPI, the number of parameters ports per item, is the ratio between the number of Parameters interfaces and the number of component items (including the component implementations) in the java Modelio model, or more formally : PPI = NCP / (NCI + NIM).

**[InterfaceByComponentRatio](InterfaceByComponentRatio)** :The average number of Interfaces realised by each compnents in analysed project.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMTS Tool (Hawk Server)).


**[ClassComplexityIndex](ClassComplexityIndex)** :The moy of direct subclasses of a class. A class
		implementing an interface counts as a direct child of that interface.
		(Modelio Measure : Measure apply to Modelio project by the
		intermediary on the MMT Tool (Hawk Server)).
	

**[ClassDependeciesRatio](ClassDependeciesRatio)** :The average number of dependencies from a class.
		(Modelio Measure : Measure apply to Modelio project by the intermediary on the
		MMT Tool (Hawk Server)).
	

**[PackageDependeciesRatio](PackageDependeciesRatio)** :The average number of dependencies from a package.
		(Modelio Measure : Measure apply to Modelio project by the
		intermediary on the MMT Tool (Hawk Server)).
	

**[ModelAbstractnessIndex](ModelAbstractnessIndex)** :The % of abstract classes (and interfaces) divided by the
		total number of types in a package.
		(Modelio Measure : Measure apply to Modelio project by the intermediary on the
		MMT Tool (Hawk Server)).
	

**[SoftwareComponentDecomposition](SoftwareComponentDecomposition)** :The number of software compoments identified in an
		application architecture.
		(Modelio Measure : Measure apply to Modelio project by the intermediary on the
		MMT Tool (Hawk Server)).
	

**[TextFieldQuery](TextFieldQuery)** :Type EOL query in the text field for the Archimate project repository. Ex: return Concept.latest.all.size

**[hawk-important-elements](hawk-important-elements)** :Number of important elements. An element is considered important if its importance score is superior to a specified importance value

**[predefined-complex-queries](predefined-complex-queries)** :
	    Provides a number of predefined queries for an archimate repository : 
	    Avg_ImportanceScore.eol, 
	    NumberOfBusinessElements.eol, 
	    Max_ImportanceScore.eol, 
	    NumberOfTechnologyElements.eol, 
	    Median_ImportanceScore.eol, 
	    Quartile1_ImportanceScore.eol, 
	    Min_ImportanceScore.eol, 
	    Quartile3_ImportanceScore.eol, 
	    NumberOfApplicationElements.eol
    

**[NumberOfRequirement](NumberOfRequirement)** :Total number of Requirement defined in the selected scope. 
 (Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[RequirementCoverageIndice](RequirementCoverageIndice)** :The average number of requirements tracing an architecture model.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfGoals](NumberOfGoals)** :Total number of Goals defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfTests](NumberOfTests)** :Total number of Tests defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfRisks](NumberOfRisks)** :Total number of Risks defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfBusinessRule](NumberOfBusinessRule)** :Total number of Business Rule defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[RequirementTracabilityToImplementationIndice](RequirementTracabilityToImplementationIndice)** :The % of  requirement of tracing an implementation model.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[RequirementComplexityIndice](RequirementComplexityIndice)** :The average number of sub requirements defined to rafine an existing requirement.	
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[RequirementsSatisfactionQualityIndice](RequirementsSatisfactionQualityIndice)** :Percentage of requirements that have been satisfied.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[RequirementTracabilityToTestIndice](RequirementTracabilityToTestIndice)** :The % of  requirement of tracing a  test model.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfComposedComponents](NumberOfComposedComponents)** :Count the number of Interface annotated @ComposedComponent in Java Model.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfComponentTypes](NumberOfComponentTypes)** :NCT is the total number of interfaces component types in the java Modelio model. Along with the total number of data, this metric provides an idea of the functional richness of the modelled application.
 (Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfComponentParameters](NumberOfComponentParameters)** :NCP is the total number of parameters interfaces in the java Modelio model. The parameters give an indication about the reusability and the adaptability of the application.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfDataLayers](NumberOfDataLayers)** :Count the number of Components annotated @DataLayer in Java Model
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfSynchronizedComponents](NumberOfSynchronizedComponents)** :Count the number of  Components annotated @Synchronized.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfServices](NumberOfServices)** :Count the number of method in @ComponentServices interfaces.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfReplicableComponents](NumberOfReplicableComponents)** :Count the number of  Components annotated @Replicable.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[ClassComplexityInheritance](ClassComplexityInheritance)** :The Class Complexity due to Inheritance (CCI) metric measures  the complexity of OO code design due to the inheritance and its maintainability. It returns a cognitive weight which a low value means a better design information.
This metric computes the cognitive weight of a class computing the weight of each methods and adds the complexity weights of the directly inherited classes. Then to compute the full code weight, CCI adds the weight of each class if there are in the same level or multiply  if there is derivation link.

**[NumberOfTransactionalComponents](NumberOfTransactionalComponents)** :Count the number of  Components annotated @Transactional.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfComponentImplementations](NumberOfComponentImplementations)** :NIM is the total number of component implementation classes in the java Modelio model. This number is generally close from the number of component types as most often a unique implementation is provided for each component type.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfFailoverableComponents](NumberOfFailoverableComponents)** :Count the number of  Component type annotated @Failoverable
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfLogicLayers](NumberOfLogicLayers)** :Count the number of Components annotated @LogicLayer in Java Model
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfAggregatedComponents](NumberOfAggregatedComponents)** :NAC is the total number of aggregated components in the java Modelio model. Along with the number of composed components, this metric reflects the usage of the software decomposition in the modelled application.
 (Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfComponentServices](NumberOfComponentServices)** :NCS is the total number of services interfaces in the java Modelio model. Services are provided from lower layers and notably the sensors to the upper layers managing the operators actions. They reflect the richness of operator actions and parametering of the sensors.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfEvents](NumberOfEvents)** :NCE is the total number of method in @ComponentEvents interfaces
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfParameters](NumberOfParameters)** :NumberOfParameters is the total number of methods in @ComponentParameters.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfComponentEvents](NumberOfComponentEvents)** :NCE is the total number of events interfaces in the java Modelio model. Events are produced from lower to upper layers. They reflect the functional richness of the sensors but also of the data produced by the data fusion process.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfPresentationLayers](NumberOfPresentationLayers)** :Count the number of Components annotated @PresentationLayer in Java Model
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfEntities](NumberOfEntities)** :Count the number of  Classes or Interfaces annotated @Entity
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfDataIdentifiers](NumberOfDataIdentifiers)** :Count the number of  Classes or Interfaces annotated @DataId
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfRemotablePorts](NumberOfRemotablePorts)** :Count the number of  Port interfaces annotated @Remotable
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfData](NumberOfData)** :NDA is the total number of data in the java Modelio model. The number of data is related to the functional richness of the application.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).

**[NumberOfComponent](NumberOfComponent)** :Total number of Components defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfInterfaces](NumberOfInterfaces)** :Total number of interfaces in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfUseCase](NumberOfUseCase)** :Total number of UseCases defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfActors](NumberOfActors)** :Total number of Actors defined in the selected scope.
		(Modelio Measure : Measure apply to Modelio project by the
		intermediary on the MMT Tool (Hawk Server)).
	

**[NumberOfClasses](NumberOfClasses)** :Total number of classes in the selected scope
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfFields](NumberOfFields)** :Total number of fields defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfMethods](NumberOfMethods)** :Total number of methods defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


**[NumberOfPackage](NumberOfPackage)** :Total number of Packages defined in the selected scope.
(Modelio Measure : Measure apply to Modelio project by the intermediary on the MMT Tool (Hawk Server)).


## SonarQube V5.6
**[SonarQubeMetric56](SonarQubeMetric56)** : SonarQube 5.6 : Provide measure of selected metric. 

**[SonarQubeAnalysis56](SonarQubeAnalysis56)** : SonarQube 5.6 : Provide measures of selected metrics. If
		no metric is specified (Metrics field left blank), all metrics are
		provided.
	


