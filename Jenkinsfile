pipeline{
    agent {
        label 'dynamic-agent'
    }
    environment{
        OS = 'Fedora'
    }
    parameters {
        string(
            name: "StringVariable",
            defaultValue: "TestString",
            description: "This is a string variable"
        )
        choice(
            name: "ChoiceVariable",
            choices: ["1","2","3"],
            description: "This is chocie variable"
        )
        booleanParam(
            name: "BooleanVariable",
            defaultValue: true,
            description: "This is Boolean Variable"
        )
        
    }
    stages{
        stage("Build"){
            when{
                expression{
                    return params.ChoiceVariable == '1'
                }
            }
            steps{
                echo "This is ${params.StringVariable}"
                echo "This is evironemnt vars ${env.OS}"

                sh '''
                echo "this is build stage"
                '''
            }
            
        }
        stage("Test"){
            steps{
                sh '''
                echo "this is test stage"
                '''
            }
        }
        stage("Deploy"){
            steps{
                sh '''
                echo "this is build deploy"
                '''
            }
        }
    }
    post {
        success{
            echo "The build is SUCCESS"
        }
        failure{
            echo "The build is FAILED"
        }
        aborted{
            echo "The build job is ABORTED"
        }
        changed{
            echo "The build is CHANGED from last exectuion"
        }
        always{
            echo "This will always execute"
        }
        unstable{
            echo "The build is UNSTABLE"
        }
    }
  }
