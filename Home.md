# Welcome to the high-availability-task wiki!
## Installation
* Download the project
```
$ git clone https://github.com/mareimorsy/high-availability-task.git
$ cd high-availability-task-master/
```
```
$ vagrant up
```
Please wait until it finishes, then visit

http://192.168.33.20:1337

### Notes
* The container base image of the application has an issue which makes the request to NodeAPI container timing out as specified in that link :
https://github.com/ealeksandrov/NodeAPI/issues/35
so, I have spent the whole day trying to figure out what is wrong with that image, then I have managed to solve this problem by making my own node container

* I made my own haproxy container and configured it

* I made a simple nodeJS server that is running on port 9000 and 9001 instead of the real app because I can't figure out how to replicate the application server with the same mongo database yet -but I'm working on it-

* As the app server is going to run on the same machine, so it has to run on different ports, so there is no need for another container ... that's why I made just only one container that is running and listening on port 9000 and 9001 ... coz in this demo it has the same effect
`
docker run -d -p 9000:9000 -p 9001:9001 -v /home/vagrant/app:/app mareimorsy/node:6.10.3 node /app/server.js
`


