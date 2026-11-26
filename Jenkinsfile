@Library('jenkins-library')

pipeline {
    agent any

        parameters {
            booleanParam(name: 'DO_BUILD', defaultValue: true, description: 'Run the build steps')

        }

         environment {
                FOLDER_NAME = "myapp"
            }

            triggers {
                pollSCM('H/2 * * * *')
            }

    stage('Build app') {
                agent { label 'java && docker' }
                tools {
                    maven 'mvn'
                    jdk 'jdk-21'
                }
                when {
                    beforeAgent true
                    expression { return params.DO_BUILD }
                }
                steps {
                    buildAndArchiveJava()
                }
                post {
                    always {
                        buildModulePost()
                    }
                }
            }

    post {
        always {
            deleteDir()
        }
    }
}
