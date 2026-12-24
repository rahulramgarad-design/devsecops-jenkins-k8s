pipeline {
  agent any
  tools { 
        maven 'Maven_3_9_16'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {	
		sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=rahulramgarad-design_juiceshop -Dsonar.organization=rahulramgarad-design -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=8988537d064a444cae8927b779baf62b'
			}
        } 
  }
}
