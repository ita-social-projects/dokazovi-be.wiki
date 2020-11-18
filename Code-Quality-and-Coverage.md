### Table of Contents
- [Tools](#tools) 
- [Scheme](#scheme)  
- [Running and publishing reports to SonarCloud from local machine](#running-and-publishing-reports-to-SonarCloud-from-local-machine)
  - [Configuration](#configuration)
  - [Publishing reports](#Publishing-reports) 
- [Running SonarCloud analysis using GitHub Actions](#running-sonarcloud-analysis-using-github-actions)
  - [SonarCloud setup](#SonarCloud-setup)   
  - [GitHub setup](#GitHub-setup)   
  - [Gradle setup](#Gradle-setup)   
  - [Actions setup](#Actions-setup)   
- [Example](#example)

### Tools
   The following tools are used for code coverage and static code analysis:
   * JaCoCo Java code coverage plugin - [Jacoco](https://www.jacoco.org/)
   * SonarQube plugin - [SonarQube](sonarqube.org)
   * SonarCloud service - [SonarCloud](https://sonarcloud.io/dashboard?id=ita-social-projects_dokazovi-be)

### Scheme 
<img src="https://user-images.githubusercontent.com/12609876/99080841-89c5df80-25ca-11eb-9c2a-64049c1c2e58.png" width="700">

### Running and publishing reports to SonarCloud from local machine
#### Configuration:
Make sure that Gradle task `sonarqube` in `build.gradle` file is correctly configured:

<img src="https://user-images.githubusercontent.com/12609876/99082041-508e6f00-25cc-11eb-9383-11991b91b023.png" width="700">

The credentials can be obtained from [Vitalii Kulinsky](https://github.com/KarkabsisV)

#### Publishing reports:
 
In order to push coverage and other code analysis data you need to run Gradle task `sonarqube`:
1. From IntelliJ IDEA select the Gradle tab and run `sonarqube` task
<img src="https://user-images.githubusercontent.com/12609876/99082739-3739f280-25cd-11eb-9ca2-ba7a607b6592.png" width="700">

2. After completion you will find report data in your SonarCloud(SonarQube) UI.

### Running SonarCloud analysis using GitHub Actions

#### SonarCloud setup

The credentials and instructions for GitHub Actions can be found in the SonarCloud account in the Administration -> Analysis Method section:

<img src="https://user-images.githubusercontent.com/12609876/99543338-be1b1080-29bb-11eb-8ed1-094b1db7398a.png" width="700">

#### GitHub setup

Sonar token obtained from the previous step should be added to the GitHub repository settings in the Secrets section:

<img src="https://user-images.githubusercontent.com/12609876/99543561-fae70780-29bb-11eb-8c2d-173813e7742f.png" width="700">

#### Gradle setup

```Groovy
sonarqube {
	tasks['sonarqube'].dependsOn jacocoTestReport
	properties {
		property "sonar.host.url", "https://sonarcloud.io"
		property "sonar.projectKey", "ita-social-projects_dokazovi-be"
		property "sonar.organization", "ita-social-projects"
		property "sonar.jacoco.reportPaths", "$buildDir/reports/jacoco/test/jacocoTestReport.xml"
		property "sonar.coverage.exclusions", "**/*.sql," +
				"src/main/java/com/softserveinc/dokazovi/entity/**," +
				"src/main/java/com/softserveinc/dokazovi/dto/**," +
				"src/main/java/com/softserveinc/dokazovi/config/**"
	}
}
```
`sonarqube` task depends on `jacocoTestReport` task since it generates coverage reports used by the Sonar scanner.
In turn `jacocoTestReport` depends on `test` task.

#### Actions setup

Workflow for SonarCloud Code Analysis is located in [develop/.github/workflows/Build_and_Test.yml](https://github.com/ita-social-projects/dokazovi-be/blob/develop/.github/workflows/Build_and_Test.yml) file.

The action is triggered when new code is pushed to the **develop** branch or when Pull-request is created or changed.

### Example

As a result of workflow SonarCloud status bar will be reflected in the pull request:
<img src="https://user-images.githubusercontent.com/12609876/99556116-ce39ec80-29c9-11eb-9255-ddb6e690eabd.png" width="700">
