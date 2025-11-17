pipeline {

  agent any 
tools {
  maven 'maven__01'
  jdk 'JDK_home'
}

  stages {

    stage(Clean and Build){
      steps {
        bat 'mvn clean install package'
        echo "Build Successfully Completed"
      }
    }
  }
  
}
