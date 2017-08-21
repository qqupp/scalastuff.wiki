Mongo is an External service and needs to be Installed, configured, and most important needs to be up when you need it otherwise it would not work!

Install with: `sudo apt-get install mongodb`
You can also install with docker: `docker run `


We are using a mongo docker container https://hub.docker.com/_/mongo/
pull the image with and make sure it's the 3.4.7 version 
```
docker pull mongo:3.4.7
```
run the container with 
```
 docker run --name scalastuff-dev -d mongo
 docker start <id>
```
To get inside
```
docker exec -it scalastuff-dev /bin/bash
```


and insert the following 
```js
// this command is a shortcut for:
//    $ mongo
//    > use scalastuff-dev
mongo scalastuff-dev

db.eightballreply.insert({ "message" : "Yes" })
db.eightballreply.insert({ "message" : "No" })
db.eightballreply.insert({ "message" : "Maybe" })
db.eightballreply.insert({ "message" : "I don't know" })
db.eightballreply.insert({ "message" : "Can you repeat the question?" })
db.eightballreply.insert({ "message" : "Absolutely no!" })
db.eightballreply.insert({ "message" : "Forget about it!" })
db.eightballreply.insert({ "message" : "Tomorrow is a good day to die." })
```