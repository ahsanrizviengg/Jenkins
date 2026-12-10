pipeline{
    agent any

    // Check the GitHub repository for new commits every 2 minutes and run the pipeline when one is found
    triggers{
        pollSCM('H/2 * * * *')
    }

    environment {
        PROJECT                = "SIT753-Pipeline"
        STAGING_ENVIRONMENT    = 'AWS EC2 staging instance'
        PRODUCTION_ENVIRONMENT = 'AWS EC2 production instance'
        NAME                   = 'AhsanRizvi'
    }
    stages{
        stage('Build'){
            steps{
                echo "Build started!!"
                echo "Fetching the source code from GitHub, commit ${env.GIT_COMMIT} on ${env.GIT_BRANCH}, into ${env.WORKSPACE}"
                echo "Task: Compile the code and package it into a deployable JAR file"
                echo "Tool: Maven"
                echo "Build completed!"
            }
        }
        stage('Unit and Integration Tests'){
            steps{
                echo "Unit and Integration Tests started!"
                echo "Task: Run unit tests to check that each part of the code works as expected"
                echo "Tool: JUnit"
                echo "Task: Run integration tests to check that the components of the application work together as expected"
                echo "Tool: Testcontainers"
            }
            post{
                always{
                    echo "==========Always Printed Report=========="
                }
                success{
                    echo "==========Tests completed successfully!=========="
                }
                failure{
                    echo "==========Tests failed!=========="
                }
            }
        }
        stage('Code Analysis'){
            steps{
                echo "Code Analysis started!"
                echo "Task: Analyse the code for bugs, code smells and duplication to make sure it meets industry standards"
                echo "Tool: SonarQube"
                echo "Code Analysis completed!"
            }
        }
        stage('Security Scan'){
            steps{
                echo "Security Scan started!"
                echo "Task: Scan the code and its dependencies to identify any security vulnerabilities"
                echo "Tool: Snyk"
                echo "Security Scan completed!"
            }
        }
        stage('Deploy to Staging'){
            steps{
                echo "Deployment to Staging started!"
                echo "Task: Deploy the application to the staging server: ${env.STAGING_ENVIRONMENT}"
                echo "Tool: AWS CodeDeploy"
                echo "Deployment to Staging completed!"
            }
        }
        stage('Integration Tests on Staging'){
            steps{
                echo "Integration Tests on Staging started!"
                echo "Task: Run integration tests on ${env.STAGING_ENVIRONMENT} to check the application works as expected in a production-like environment"
                echo "Tool: Selenium"
                echo "Integration Tests on Staging completed!"
            }
        }
        stage('Deploy to Production'){
            steps{
                echo "Deployment to Production started!"
                echo "Task: Deploy the application to the production server: ${env.PRODUCTION_ENVIRONMENT}"
                echo "Tool: AWS CodeDeploy"
                echo "Deployment of ${env.PROJECT} to Production completed by ${env.NAME}!"
            }
        }
    }
}
