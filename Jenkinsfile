pipeline{
  agent any

  stages{

    stage('Clone'){
      steps{
        git url : 'https://github.com/Do-star-bot/ex.git',
          branch : 'main'
      }
    }

    stage('Run Script'){
      steps{
        sh 'chomd +x script.sh'
        sh './script.sh'
      }
    }
  }
}
