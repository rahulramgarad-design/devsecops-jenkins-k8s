pipeline {
  agent any
  tools { 
        maven 'Maven_3_9_16'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {	
		sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=rahulramgarad-design_juiceshop -Dsonar.organization=rahulramgarad-design -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=acf3c2045cd7f34a892a57441b1e3cb1f296b96c'
			}
        } 
  }
}
