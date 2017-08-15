# MessageController

## API
```
GET    /message/?           index
GET    /message/:id         show(id: Int)
DELETE /message/:id         destroy(id: Int)

GET    /message/new         new
POST   /message             create

GET    /message/:id/edit    edit(id: Int)
PUT    /message/:id         update(id: Int)
```

## Front-end/Browser
Html5 doesn't support `DELETE` and `PUT` methods in forms, so the verbs and paths are slightly different from an API.

```
GET    /message/?           index
GET    /message/:id         show(id: Int)
POST   /message/:id/delete  destroy(id: Int)

GET    /message/new         new
POST   /message             create

GET    /message/:id/edit    edit(id: Int)
POST   /message/:id/edit    update(id: Int)
```
