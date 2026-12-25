pipeline {
    agent any

    stages {
        stage('Validate Application') {
            steps {
                echo 'Validating Payment Application'

                sh '''
                    if [ -f index.html ]; then
                        echo "index.html exists"
                    else
                        echo "index.html is missing"
                        exit 1
                    fi
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building Payment Application'
                sh 'ls -l'
            }
        }
    }
}
