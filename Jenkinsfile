pipeline{
    agent {
        label 'dynamic-agent'
    }
   stages{
       stage(checkoout){
           steps{
               sh 
               '''
               git clone https://github.com/hectorcanto/pytest-samples.git
               ls -lrt 
               pwd
               '''
           }
       }
       stage(pip install){
           steps{
               ehco test
           }
       }
      stage(pytest){
           steps{
               ehco test
           }
       }
      stage(docker build){
           steps{
               ehco test
           }
       }
   }
}
