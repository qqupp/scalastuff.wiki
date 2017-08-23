Mongo is an External service and needs to be Installed, configured, and most importantly needs to be up when you need it otherwise the application will not work!

Configure MongoDB to localhost:27017 

Install with: 
```
sudo apt-get install mongodb
```

You can also use a mongo docker container https://hub.docker.com/_/mongo/

Pull the image and make sure it's the `3.4.7` version:
```
docker pull mongo:3.4.7
```

Then run the image to create the container and bind 0.0.0.0:27017 to the docker container with
```
 docker run --name scalastuff-dev -p 27017:27017 -d mongo:3.4.7
```

After it's created, you start the container from then on with
```
docker start scalastuff-dev
```

To get inside
```
docker exec -it scalastuff-dev /bin/bash
```

And insert the following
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