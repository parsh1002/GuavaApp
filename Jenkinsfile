pipeline{

agent any

tools{
maven 'Maven'
}
stages{
stage('Checkout'){
steps{
git branch : 'main', url : 'https://www.github.com/parsh1002/GuavaApp.git'
}
}
stage('Build'){
steps{
sh 'mvn clean install'
}
}
stage('Test'){
steps{
sh 'mvn test'
}
}
stage('Run Application'){
steps{
sh 'java -jar target/GuavaApp-1.0-SNAPSHOT.jar'
}
}
}

post{
success{
echo 'Build success'
}
failure{
echo 'BUild failed'
}
}
}
