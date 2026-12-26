pipeline{
    
    agent {label "ubuntu"}

    stages{
        
        stage("Code"){
            steps{
                echo "Getting code from the repo"
            }
        }

        stage("Build"){
            steps{
                echo "This is a build stage"
            }
        }

        stage("Test"){    
            steps{
            echo "It is testing stage"
            }
        }

        stage("Deploy"){
            steps{
                echo "It is a deployemnt stage"
            }

        }
    }
}