pipeline {
    agent any

    parameters {
        choice(
            name: 'PROJECT_DIR',
            choices: ['Maven-Project', 'Gradle-Project', 'Invalid-Project'],
            description: 'Select the project to build'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Detect Build Tool') {
            steps {
                dir("${params.PROJECT_DIR}") {
                    script {
                        if (fileExists('pom.xml')) {
                            env.BUILD_TOOL = 'MAVEN'
                            echo 'Maven project detected!'
                        }
                        else if (fileExists('build.gradle') ||
                                 fileExists('build.gradle.kts')) {
                            env.BUILD_TOOL = 'GRADLE'
                            echo 'Gradle project detected!'
                        }
                        else {
                            error 'No Maven or Gradle build file found!'
                        }
                    }
                }
            }
        }

        stage('Build') {
            steps {
                dir("${params.PROJECT_DIR}") {
                    script {
                        if (env.BUILD_TOOL == 'MAVEN') {
                            def mvnHome = tool 'Maven-3.10.3'
                            withEnv(["PATH+MAVEN=${mvnHome}\\bin"]) {
                                bat 'mvn -B clean package'
                            }
                        }
                        else {
                            def gradleHome = tool 'Gradle-9.9.4'
                            withEnv(["PATH+GRADLE=${gradleHome}\\bin"]) {
                                bat 'gradle clean build'
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }
        failure {
            echo 'BUILD FAILED!'
        }
    }
}