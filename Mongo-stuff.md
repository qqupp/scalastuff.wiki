Mongo is an External service and needs to be Installed, configured, and most important needs to be up when you need it otherwise it would not work!

Install with: `sudo apt-get install mongodb`
You can also install with docker: `docker run `

Version in use is `3.4.7`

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