pipeline{
    agent any
    environment {
        PROJECT                = "TASK5.1P"
        DIRECTORY_PATH         = '/jenkins_home/workspace/sit753-task5_1'
        TESTING_ENVIRONMENT    = 'SIT753-Testing'
        PRODUCTION_ENVIRONMENT = 'SIT753-Production'
        NAME                   = 'AhsanRizvi'
    }
    stages{
        stage('Build'){
            steps{
                echo "Build started!"
                echo "Fetching the source code from the directory path specified by ${env.DIRECTORY_PATH} environment variable"
                echo "Compile the code and generate any necessary artefacts"
                echo "Build completed!"
            }
        }
        stage('Test'){
            steps{
                echo "Test started!"
                echo "Unit tests"
                echo "Integration tests"
            }
            post{
                always{
                    echo "==========Always Printed Report=========="
                }
                success{
                    echo "==========Test completed successfully!=========="
                }
                failure{
                    echo "==========Test failed!=========="
                }
            }
        }
        stage('Code Quality Check'){
            steps{
                echo "Code Quality Check started!"

                echo "Check the quality of the code"

                echo "Code Quality Check completed!"
            }
        }
        stage('Deploy'){
            steps{
                echo "Deployment started!"
                echo "Deploy the application to a testing environment specified by the environment variable at ${env.TESTING_ENVIRONMENT}"
                echo "Deployment completed!"
            }
        }
        stage('Approval'){
            steps{
                echo "Approval started!"
                echo "Waiting for manual approval from ${env.NAME}..."
                sleep(time: 10, unit: 'SECONDS')
                echo "Approval received, continuing the pipeline"
                echo "Approval completed!"
            }
        }
        stage('Deploy to Production'){
            steps{
                echo "Deployment to Production started!"
                echo "Deploy the code to the production environment: ${env.PRODUCTION_ENVIRONMENT}"
                echo "Deployment of ${env.PROJECT} to Production completed!"
            }
        }
        
    }
}