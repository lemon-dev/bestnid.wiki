### Etapa de Elicitación de Requerimientos


***


#### Primera entrevista - 17/03/2015
Concurrimos a la primera entrevista con nomás conocimiento de la aplicación que tenía en mente el cliente que los requerimientos que se muestran en el párrafo anterior.
    Si bien quedaron algunos aspectos sin cubrir, la entrevista cumplió las expectativas para una primera cita, la misma se produjo en un buen clima y el cliente se mostró dispuesto a responder todas inquietudes.
    Como resultado se pudo obtener una vista de la especificación general del sistema, y un pie para ahondar en aspectos más concretos y particulares en el próximo encuentro.

#### Reunión de equipo - 28/03/2015
Luego de haber concluido con la primera entrevista, decidimos juntarnos para empezar a bosquejar los primeros modelos de las funcionalidades principales de la aplicación, con los resultados que se ven a continuación:

![paginainiciointerfaces](https://cloud.githubusercontent.com/assets/11562125/7000107/f5f52744-dbf0-11e4-8814-2587c368defc.jpg)
Boceto de la página de inicio con dos variantes - 1.Inicio con vista directa al catálogo - 2.Inicio con una portada y barra de búsqueda.


![registrarse](https://cloud.githubusercontent.com/assets/11562125/7000105/ed079270-dbf0-11e4-8c61-3b26d3a39cb4.jpg)
Boceto del proceso de registro de usuario.


![publicar](https://cloud.githubusercontent.com/assets/11562125/7000100/d4f0f6ae-dbf0-11e4-8173-203f3bee6112.jpg)
Boceto del proceso de publicación de una subasta.


![ofertar](https://cloud.githubusercontent.com/assets/11562125/7000110/16b9897a-dbf1-11e4-8619-faddaa687af6.jpg)
Boceto del proceso de ofertar en una subasta.


#### Segunda entrevista - 31/03/2015
En esta entrevista, se pudieron profundizar ciertos aspector que quedaron pendientes anteriormente. De esta manera se logró obtener la información suficiente como para tener una idea más precisa acerca de detalles del sistema.
    Si bién han quedado ciertos detalles pendientes tales como cuestiones de diseño e implementación más específicas del sistema, pero podemos concluir en que poseemos los datos necesarios para concluir las primeras etapas de desarrollo del proyecto.

#### Especificación de Requerimientos del Sistema (ERS o SRS en inglés) - 06/04/2015
Luego de reunir todos los requerimientos, procedemos a realizar el documento de especificación de los requerimientos en el cual se proporcionará información detallada acerca de los mismos

#### Diagrama de Entidad Relación (DER) - 20/04/2015
Luego de evaluar con el cliente el modelado de los datos (y sus relaciones), llegamos al modelo de mostrado a continuación:

![DER](https://github.com/lemon-dev/bestnid/blob/master/entregas/DER_final.jpg?raw=true)

#### Historias de Usuario (Pila de Producto) - 20/04/2015
Las historias representan las funcionalidades a desarrollar para el sistema, como por ejemplo "Como usuario deseo poder registrarme para realizar subastas, y ofertas a subastas". Estas fueron extraídas de las entrevistas con los clientes y de pedidos explícitos de parte de los mismos, donde surgieron dudas con respecto al manejo de los usuarios y usuario administradores, lógicas del negocio, entre otras cosas. Que pudieron ser resueltas, y fueron definidas en el sitio de manejo de Historias de Usuario con el cuál nos manejaremos en el equipo durante la etapa de desarrollo, [www.pivotaltracker.com](www.pivotaltracker.com).
En el sitio las historias de usuario son organizadas siguiendo el metodología iterativa e incremental de proceso de Scrum, poseyendo un Product Backlog, Sprint Backlog, así como otros más especificos del sistema.
Recomendamos el sitio para manejar proyectos con modelos de proceso de este estilo.

#### Videoconferencia de equipo - 11/05/2015
En el día de la fecha hemos realizado una videoconferencia para discutir acerca de los posibles riegos del proyecto, asignándole a estos una probabilidad y un impacto estimativos. Ademas se ha actualizado la pila de producto agregando nuevas historias de usuario. También se ha debatido acerca de las diferentes opciones que se tendrán en cuenta a la hora de desarrollar la interfaz de usuario .

#### Reunión de grupo - 14/05/2015
En el día de la fecha el equipo se reunión para hacer la evaluación sobre el tratamiento de los riesgos discutidos en la anterior reunión. Asignadóle una estrategia de mitigación y de contingencia a cada uno.