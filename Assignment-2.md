# Components
## Gateway Server
```
docker pull jeffrav/gateway
docker run --name gateway -it jeffrav/gateway -p 8000:8000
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
1. Clone Master Branch of this Repo
2. Open index.html **Issue: Please open the index.html in the same box as Gateway.**
3. Enter value in Input Text field and click test button

# Testing
* On clicking the test button, you be able to see that the message been passed through Gateway, nodejs, python and java servers
* Currently this is an async operation and so you the gate service responds immediately.
* But the message reaches the end of the stack i.e Java server
