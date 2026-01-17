pipeline{
    agent {
        node {
            label 'AGENT-1'
        }
    }
    environment {
        COURSE = "Jenkins"
        appVersion = ""
    }
    options {
        timeout(time : 10, unit : 'SECONDS')
        disableConcurrentBuilds()
    }
   

    //this is build section
    stages {
        stage('Build')
        {
            steps {
                script {
                      def packageJSON = readJSON file : 'package.json'
                      appVersion = packageJSON.version
                      echo "app version : ${appVersion}"
                }
            }
        }
        stage('Test')
        {
            steps {
                script {
                  sh  """ echo "Building building some things" """
                  }
            }
        }
        stage('Deploy')
        {
            steps {
               script {
                  sh  """ echo "Building" """
                  }
            }
        }
    }
    post {
        always {
            echo 'I will always say hello again!'
            cleanWs()
        }
 
        success {
            echo "I will run if success"
        }
        failure {
            echo "I will run failure"
        }
        aborted  {
            echo "pipeline is aborted"
        }
    }
}
