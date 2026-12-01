pipeline {
agent any
tools {
maven 'Maven_3'
}
stages {
stage('Checkout') {
steps {
git 'https://github.com/shamanthraj2812-ops/exp6.git'
}
}
stage('Build') {
steps {
sh 'mvn clean package'
}
}
stage('Docker Build') {
steps {
sh 'docker build -t username/demoapp:latest .'
}
}
stage('Docker Push') {
steps {
sh 'docker push username/demoapp:latest'
}
}
}
post {
success {
mail to: 'developer@email.com',
subject: 'Build Successful',
body: 'Jenkins build completed successfully.'
}
failure {
mail to: 'developer@email.com',
subject: 'Build Failed',
body: 'Jenkins build failed. Please check logs.'
}
}
}
