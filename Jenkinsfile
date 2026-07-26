// Enviornment Variables

// 1. Custom Environment Variables:
   Pipeline{
        agent any
        environment {
            CUSTOM_VAR1 = 'value1'
            CUSTOM_VAR2 = 'value2'
        }
        stages{
            stage('variable-test'){
                steps{
                    echo "Custom Variable 1: ${CUSTOM_VAR1}"
                    echo "Custom Variable 2: ${CUSTOM_VAR2}"
                }

            }
        }
   }


   // 2. Built-in Environment Variables:
    Pipeline{
          agent any
          stages{
                stage('variable-test'){
                 steps{
                      echo "Build Number: ${env.BUILD_NUMBER}"
                      echo "Job Name: ${env.JOB_NAME}"
                      echo "Workspace: ${env.WORKSPACE}"
                 }
    
                }
          }
    }