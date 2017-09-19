# Automation
<b>Code Base: </b> Master branch
[[/images/Assignment 2.png|Architecture]]

## Quick
1. Jenkins http://149.165.156.66:8080
2. Please send me a mail for Jenkins Username/password
3. Trigger SGA Build in jenkins home.
## (Optional) Using Pipeline
1. Install ssh-agent plugin in Jenkins
2. Configure the Jenkins Credentials for ssh into VM in Jenkins (Id as 'PR')
3. Create new pipeline project and use "assignment/build/Jenkinsfile" for building the project

# Testing
* Goto [http://149.165.169.92:7000](http://149.165.169.92:7000) or if you follow the optional info then http://ip:7000. Currently, this is an async operation and so you the gate service responds immediately. Testing is a two-step process 1. we post the job 2. we check if the job is completed
1. Click the post button to post a job
2. Then click the test button to check if it's completed. If you don't see your text input, then please click the test button multiple times. Each time a message is pulled from the queue. So at the end, you should be able to see your message.

# Manual Process
For manually pulling the docker for testing.
## Gateway Server
```
docker pull jeffrav/gateway
docker run --name gateway -p 8000:8000 -it jeffrav/gateway
```
## NodeJS Server
```
docker pull jeffrav/nodejs
docker run --name nodejs -it jeffrav/nodejs
```
## Python Server
```
docker pull jeffrav/python
docker run --name python -it jeffrav/python
```
## Java Server
```
docker pull jeffrav/java
docker run --name java -it jeffrav/java
```
# API
```
docker pull jeffrav/ui
docker run --name ui --link gateway -p 7000:7000 jeffrav/ui
```