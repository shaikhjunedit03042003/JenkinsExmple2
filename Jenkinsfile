pipeline{
    stages{

        stage('Checkout'){
            steps{
            git 'https://github.com/shaikhjunedit03042003/JenkinsExmple2.git'

        }}

        stage('Build and Test'){
            steps{
                sh 'mvn test'
            }
        }
        stage('Publish Test Result'){
            step{
                junit '**/target/surefire-reports/*.xml'
            }
        }

    }

    post{
        always{
            mail to:'shiakhjunedit@gmail.com',
            subject:'Jenkins Build Report',
            body:"""\ 
            Hello Team,

The Jenkins build has completed.

Build Status: ${currentBuild.currentResult}
Project: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Check console output at: ${env.BUILD_URL}

Thanks,
Jenkins
            """

        }
    }
}