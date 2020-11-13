### 1. Tools
   The following tools are used for code coverage and static code analysis:
   * JaCoCo Java code coverage plugin - [Jacoco](https://www.jacoco.org/)
   * SonarQube plugin - [SonarQube](sonarqube.org)
   * SonarCloud service - [SonarCloud](https://sonarcloud.io/dashboard?id=ita-social-projects_dokazovi-be)

### 2. Scheme 
<img src="https://user-images.githubusercontent.com/12609876/99080841-89c5df80-25ca-11eb-9c2a-64049c1c2e58.png" width="700">

### 3. Setup
Gradle task `sonarqube` in `build.gradle` file requires environment variables to be configured:

<img src="https://user-images.githubusercontent.com/12609876/99082041-508e6f00-25cc-11eb-9383-11991b91b023.png" width="700">

The credentials can be obtained from [Vitalii Kulinsky](https://github.com/KarkabsisV)



### 4. Publishing reports to **SonarCube**
 
In order to push coverage and other code analysis data you need to run Gradle task `sonarqube`:
1. From IntelliJ IDEA select the Gradle tab and run `sonarqube` task
<img src="https://user-images.githubusercontent.com/12609876/99082739-3739f280-25cd-11eb-9ca2-ba7a607b6592.png" width="700">
