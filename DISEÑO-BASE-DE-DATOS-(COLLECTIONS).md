## DISEÑO BASE DE DATOS (COLLECTIONS)

### Colecciones: 
* Records
* Documents
* Channels
* Lessons
* Sections
* Conversations
* Tags
* Relations
* Requests
* UsersEnrolled
* Users
* Comments
* Notifications
* Messages
* ConversationAlerts

### Records

```javascript
   var record = {
        _id: //idMongo,
        author: //idUser,
        title: //no único,
        description: //(opcional), 
        RC: [{},...], //Funciones de reproducción sobre el editor
        createAt: //fechaCreación,
        docs_count: //contador de documentos,
        votes_count: //contador de votos,
        replies_count: //contador de respuestas,
        comments_count: //contador de comentarios,
        channel_id: //canal al que pertenece,
        lesson_id: //lección a la que pertenece,
        section_id: //sección a la que pertenece dentro de una lección,
        order: //orden dentro de la lista de reproducción de la sección a la que pertenece.
        tags: [{},...], //etiquetas,
        ready: //(boolean) para conocer la disponibilidad del record.
        img: //imagen miniatura,
        duration: //duración en milisegundos de la grabación.
        isReply: //(boolean) indica si se trata de una respuesta a otro record.
        parent_id: //idMongo del record al que responde.
        track: //{_id: 'id del track en SoundCloud', link: 'link SoundCloud'}
    }; 


    //El campo RC del record será un array de objetos. Estos objetos pueden ser: 

    var obj1 = {
         time: //marca de tiempo en ms,
         toDo: //function in string a aplicar en ese momento de la reproducción
    };

    var obj1 = {
         time: ...,
         arg: //argumento para la function toDo,
         toDo: ...,
    };

    var obj2 = {
         time: ...,
         arg: ...,
         toDo: ...,
         type: //tipo de acción (solo para cambios sobre el documento: cambio de documento o de visualizacion).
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


