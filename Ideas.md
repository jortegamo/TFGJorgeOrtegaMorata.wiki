### Idea Grabación basada en documentos.

Debido a que un usuario podría querer postear ya sea una duda o una idea conformada de varios documentos, surge esta idea.

Esto implica: 
* El usuario no graba directamente. Graba documentos que él crea.
* Estos documentos pueden ser de diferente índole (.js,.css,.html,etc) y mostrarse con diferentes temas en el editor en diferentes momentos de la grabación.
* El empezar a grabar implica que existan documentos que grabar y por tanto estos documentos pueden no estar vacíos. 
* Este desarrollo es bueno en el sentido de limpieza del post. Puesto que todo queda ordenado en documentos. No es necesario borrar o andar "chafando" lo escrito anteriormente al cambiar de modo en el editor. 
* En lo que refiere a la reproducción de la grabación sólo se mostraría el editor, mostrando los cambios en los documentos conforme ha acontecido durante la grabación. 
* El usuario que quiere desarrollar más la idea grabada o responder a alguna duda, tiene acceso a los documentos. Estos documentos tendrán el estado en el que se ha producido el evento de pausa de la reproducción, o en su defecto, el estado final de la grabación, si es que el usuario quiere continuar desde el final.
* La grabación se realiza con audio y nada más. No se me ocurre ninguna mejora al realizarla con cam. El usuario que ve la grabación esta atento al editor no a la persona que la ha publicado.

En lo que respecta a almacenamiento de datos: 
* Los docs (ultimo estado) forman parte de la grabación.
* Durante la grabación estos docs deben ir actualizandose. 
* Durante la reproducción estos docs almacenados no deben tocarse. 
* Durante la reproducción se crean otros docs (manejado por funciones toDo en la lista de reproducción y un tracker.autorun) en los que ir almacenando los cambios. Esto es necesario para rescatar el estado de los docs en el caso de que el usuario que esta reproduciendo la grabación quiera pausar y desarrollar a partir de ese momento.
* Todo lo que ocurre dinamicamente mientras la template está cargada ocurre en el lado del cliente. Nada de almacenamiento en la base de datos de la aplicación.  