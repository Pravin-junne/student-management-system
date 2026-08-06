node {

    stage('Checkout') {
        checkout scm
    }

    stage('Create Virtual Environment') {
        bat 'python -m venv venv'
    }

    stage('Install Dependencies') {
        bat 'venv\\Scripts\\pip install -r requirements.txt'
    }

    stage('Run Application') {
        bat 'venv\\Scripts\\python app.py'
    }

    stage('Run Unit Tests') {
        bat 'venv\\Scripts\\pytest'
    }

    stage('Code Quality') {
        bat 'venv\\Scripts\\flake8 .'
    }

    stage('Generate Coverage') {
        bat 'venv\\Scripts\\coverage run -m pytest'
        bat 'venv\\Scripts\\coverage xml'
    }

    stage('Archive Reports') {
        archiveArtifacts artifacts: '*.xml', fingerprint: true
    }

    stage('Finish') {
        echo 'Pipeline Completed Successfully'
    }
}