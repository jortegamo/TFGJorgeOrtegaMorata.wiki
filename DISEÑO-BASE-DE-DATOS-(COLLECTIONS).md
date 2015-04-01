## DISEÑO BASE DE DATOS (COLLECTIONS)

### Colecciones: 
* Records
* Documents
* Channels
* Users
* Comments
* Notifications

### Records

```javascript
   var record = {
        _id: //idMongo,
        author: //username || "unknown",
        title: //no único,
        description: //(opcional), 
        RC: [{time: //instante, toDo: function(editor){//¿que hacer en el editor?}}, .....]
        createAt: //fechaCreación,
        votes: //votesCount,
        replies: //repliesCount,
        comments: //commentsCount,
        channel: //canal al que pertenece (opcional).
    }; 
```

### Channels 

```javascript
    var channel = {
        _id: //idMongo,
        author: //username (usuarios no autenticados no pueden crear canales),
        title: //único,
        description: //(opcional), 
        createAt: //fechaCreación,
        votes: //votesCount,
        records: //recordsCount,
        comments: //commentsCount,
        subscriptions: //subscriptionsCount
    }; 
```

### Comments

```javascript

    var comment = {
        _id: //idMongo,
        author: //username || unknown,
        message: //contenido del comentario,
        channel: //canal al que pertenece. (si es un comentario de canal),
        record: //record al que pertenece. (si es un comentario de record)
    };
```

### Documents

```javascript
    var doc = {
        _id: //idMongo,
        record: //record al que pertenecen,
        doc: {
             title: //titulo del documento (único para el record),
             theme: //tema del editor tras último cambio, 
             mode: //tema del editor tras el último cambio,
             value: //último estado del contenido del editor
        }
    };
```
### Users

Colección de usuarios de Mongo. Se pensará más en el objeto user al diseñar la página de configuración de usuario.

### Notifications

```javascript
    var notification = {
        _id: //idMongo,
        userToNotify: //username,
        userGenerator: //username || unknown,
        message: ,
        ObjNotificated: {
             title: //puede ser titulo de un canal, titulo de un record,
             id: //canalId, recordId.
        }
    };

//el mensaje sería {{userGenerator}} + {{message}} + {{object}}

```


