El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases.

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1 o 2, mañana o tarde), curso académico, nombre del proyecto (deliberaciones, almacenamiento,...) e ID de ópera. Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento elaborado en formato [wiki]. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_
* Todas las figuras deben tener una leyenda y deben ser referenciadas y explicadas en el cuerpo del texto del documento
* Evitar repetir la misma información en varios sitios. En un informe técnico se debe intentar contar las cosas en un solo sitio salvo el resumen, introducción y conclusiones en donde es frecuente repetir información y, en caso de tener que repetir algo para aclarar la lectura del texto se debe poner una referencia al sitio principal donde se dan detalles del asunto en cuestión. Ejemplo: Como se explica en la Sección X, el entorno de desarrollo que se usa en el proyecto es ZZZZ.

* Debe quedar clara, en cada bloque, la diferencia entre:
  * el **proceso abstracto** de gestión definido
  * la **herramienta** que da soporte e implementa  dicho proceso y cómo se usa dicha herramienta
  * la posible descripción de la **instalación** de dicha herramienta si es que fuera relevante y necesario. En muchos casos podría ser más práctico poner un vídeo y poner un enlace al mismo describiendo estos pasos.
  * **evidencias** de que ha seguido el proceso descrito con las herramientas descritas en su propio proyecto 
  * lecciones aprendidas si las hubiera. En este apartado se pueden poner reflexiones y lecciones aprendidas. Se hizo algo de una forma y se ha visto que, tal vez, hubiera sido mejor hacerlo de otro modo, por ejemplo. 

En el proceso abstracto se define la norma de uso del proceso sin especificar nada concreto con respecto a una herramienta determinada (e.g. Git). En la parte de cómo dar soporte a ese proceso con una herramienta determinada se especifican detalles de cómo dar soporte al proceso abstracto con la herramienta. Por último, en las evidencias se deben enlazar a partes del repositorio de su proyecto donde se pueda ver que ha seguido los procesos y herramientas descritos. Recuerde que **Las herramientas son medios que dan soporte a un proceso, no son el proceso**.

* Pensar en todo momento que el documento debería ser comprensible por otros compañeros vuestros que no hayan hecho el 
trabajo. En muchos los casos esto no suele ser así y el documento suele dar por asumidos muchos conocimientos y  no pone referencias a dónde buscar más información.

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Aguilar Alhama, Álvaro](https://github.com/AlvaroAlhama) | 62 | 57 | 314 | 6 | 9,2 | Configurar y adaptar proyecto a React + traducir de VUE a React + implementación y supervisión de funcionalidades en React + Documentación
[Cobo Guerrero, José Manuel](https://github.com/CoboJose) | 58 | 54 | 354 | 7 | 9,2 | Configurar y adaptar proyecto a React + traducir de VUE a React + implementación y supervisión de funcionalidades en React + Documentación
[Doblado Herrero, Carlos](https://github.com/cardobherUS) | 45 | 13 | 237 | 6 | 7,7 | CSS + HTML base + Animaciones envío votación + Alertas de votaciones + Cambio de Idioma + Documentación.
[Ponce Melero, Miguel](https://github.com/miguelponce82) | 43 | 16 | 209 | 7 | 3,2 |  CSS, HTML base, Popups de guía de usuario,Vista de las votaciones, y documentación
[Quintela Vela, Francisco José](https://github.com/FranQuintela) | 48 | 31 | 410 | 6 | 12,7 | CSS + HTML base + animaciones cartas + vista de listado de votaciones + layout de la página + cambio de idioma
**TOTAL** | 256  | 188 | 1524 | 32 | 42 |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
* Horas: hemos recogido las horas de cada integrante en el siguiente [excel](https://docs.google.com/spreadsheets/d/10TuEKuoisf-S_Ptem4jmZ3RZvS_7pjST2uj46LV_XP8/edit?usp=sharing).
* Commits: Podemos apreciar el número de commits en la siguiente imagen, gracias al comando `git shortlog -s -n --all --no-merges`. 

![image](https://user-images.githubusercontent.com/56033933/104858277-2c2d7680-591e-11eb-9c4d-151ceaf3ef6b.png)  

* LoC (líneas de código): Se ha seguido la siguiente estrategia. Una vez acabo el proyecto se han contado las líneas nuevas que no existían antes en el pproyecto que cada integrante ha escrito. A su vez, si una gran parte del código tuvo que ser borrado por diferentes razones, nos fuimos a una rama anterior a esta y contamos las líneas escritas.
* Test: hemos dividido los test por integrante del equipo, estando los tests de selenium con el nombre "test_nombre_selenium" y los tests de vista con el nombre "test_nombre".
* Issues: Los issues asociados a cada integrante, se podrán ver en el siguiente [enlace de Trello](https://trello.com/b/CWEBmZns/egc).
* Incremento: El incremento de cada alumno se puede observar en el issue asociado, ya que cada uno contiene una pequeña descripción en el título.

### Integración con otros equipos
Equipos con los que se ha integrado: 
* [Decide-Full-Guadalfeo-Autentificación](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion): breve descripción de la integración 
* [Decide-Full-Guadalfeo-Votaciones](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones): breve descripción de la integración 
* [Decide-Full-Guadalfeo-Visualización](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion): breve descripción de la integración

El motivo de la integración con estos equipos específicos fue debido al conocimiento de su forma de trabajo y la calidad del mismo, así como relaciones personales establecidas en los años anteriores entre algunos miembros de los mismos. Gracias a esto la comunicación durante todo el proyecto ha sido continua y fluida, facilitando así conflictos a la hora de integrar los subsistemas y siendo el trabajo mucho más ameno.

La integración de nuestro subsistema con el resto ha se ha realizado en un repositorio general dentro de la organización llamado Decide-Full-Guadalfeo-General. Cada subsistema tiene una rama en la cuál han ido integrando aquellos cambios significativos que han implementado. Se concretó una fecha específica de entrega para la unión de todos los subsistemas, y mediante "Pull Request" han ido integrando el trabajo realizado dentro de la rama Develop para mitigar posibles conflictos, resolviendo los mismos mediante ramas hotfixes y finalmente subiendo todos los subsistemas unidos y en funcionamiento a la rama master.

### Descripción del sistema
El proyecto realizado, "Decide-Full-Guadalfeo", consiste en un sistema de votaciones orientado al mundo escolar, pero sobre todo universitario. Sirve para facilitar la elección de los delegados dentro de los centros de enseñanza, los delegados de cada curso escolar y titulación y los candidatos a la delegación de alumnos. Dentro de este sistema podemos distinguir entre dos tipos de votaciones: votaciones primarias y votaciones generales. Es un sistema donde el voto es secreto y seguro, ya que cada voto es encriptado. Es un sistema desarrollado en subsistemas llamados módulos.

El Framework de Django está basado en la arquitectura [Modelo-Vista-Controlador](https://es.wikipedia.org/wiki/Modelo%E2%80%93vista%E2%80%93controlador), pero que en nuestro subsistema no afecta en gran medida ya que nos centramos en desarrollar el código ejecutado en cliente. Para ello usaremos la librería [React](https://reactjs.org/). Esta nos permite crear una vista dinámica y reactiva, es decir, que reacciona a la interacción del usuario sin tener que recargar la página a través del back-end.
Dado que configurar una instalación corriente de Node (necesario para React) con Django sin que surjan innumerables conflictos, y dificulten la integración continua, se apostó por utilizar React a través de un CDN, es decir, cuando un usuario carga la página, también obtiene el código que compone React y otros componentes necesarios de un servidor externo. Aunque esta configuración inicial fue tediosa y compleja, nos ahorro muchos problemas de integración en el futuro.
Para obtener los datos necesarios para que nuestra vista funcione, se siguieron dos estrategias:
* Se utilizo la capacidad de django de transmitir datos directamente a al template, por ejemplo, accediendo a los datos de la votación a través de esta funcionalidad.
* Se utilizó la capacidad de Django para actuar también como una API, es decir, realizamos llamadas asíncronas al servidor, que otros grupos implementaron, para traer los datos necesarios, como por ejemplo los géneros de las personas a las que se votan. Un ejemplo de este proceso se puede ver en la Imagen X, aunque cambiando el método GET por POST. Esta estrategia también la utilizamos para enviar los datos introducidos por el usuario en nuestra vista.
![REST call]( https://miro.medium.com/max/1172/1*HSiyldPgmLzQv_rOd55inw.png)
Imagen x 

Este sistema lo componen 8 módulos completamente independientes, pero están conectados entre sí mediante el uso de APIs. Para este proyecto hemos implementado mejoras en 4 de ellos, los cuales han sido "Autenticación", "Votaciones", "Cabina de Votación" y "Visualización de Votaciones". A continuación vamos a explicar el funcionamiento de cada módulo, adquirido a partir de [este enlace](https://github.com/EGCETSII/decide/blob/master/doc/subsistemas.md).

**Autenticación:** Este subsistema es el encargado de la identificación por parte de los usuarios para poder acceder a las distintas votaciones que tiene asociadas dicho usuario. También, si fuese necesario, se encargará del registro de los usuarios.

**Censo:**  Es el encargado de asociar a los distintos usuarios a las votaciones correspondientes.

**Votaciones:** Su funcionalidad principal es la definición de los tipos de votaciones, ya sea generales o primarias, las preguntas dentro de cada votación y la administración de las candidaturas.

**Cabina de votación:** Es la encargada de la interfaz para la votación, es decir de la parte visual en todo el proceso de votación desde que el usuario se registra hasta el envío de la votación.

**Almacenamiento de votos (cifrados):** Los votos se almacenan cifrados en una base de datos, donde tenemos la relación directa de votante y voto. No se puede saber la intención de voto porque el voto estará cifrado en la base de datos, pero sí tendremos la información de quién ha votado y quién no

**Recuento / MixNet:** Este subsistema es el encargado de la parte criptográfica de la votación. Es decir, se encarga del proceso de la recogida del voto, la encriptación del mismo y el envío y desencriptación del mismo a la hora del recuento de los votos. Por lo tanto no habrá forma de saber qué ha votado cada usuario.

**Post-procesado:** Esta cabina se encarga del recuento de los votos, siendo los encargados de recoger los datos obtenidos y transformarlo a un resultado coherente y legible, dando a conocer también a la persona ganadora de dicha votación. 

**Visualización de resultados:** Este último subsistema es el encargado de la visualización de todos los datos recibidos por post-procesado y mostrarlos de una manera clara y limpia.

Una vez hemos explicado los distintos módulos vamos a enumerar y explicar los incrementos aplicados por nuestro módulo, el módulo de **Cabina**.

1. **Implementar una interfaz mejorada con tecnología javascript moderna, por ejemplo React** Nuestro equipo decidió implementar la tecnología de React, ya que es algo novedoso y uno de nuestros integrantes ha realizado proyectos con dicha tecnología. De esta forma nos sería mucho más sencillo trabajar la parte visual ya que React da oportunidad a multitud de opciones.

2. **Crear preguntas de las votaciones primarias:** Para el tipo de votación "Votaciones primarias" implementamos un método donde las votaciones solo tienen 2 preguntas con múltiples posibles respuestas pero solo se puede seleccionar 1 respuesta en cada pregunta.

3. **Crear preguntas de las votaciones generales** Para el tipo de votación "Votaciones Generales" incluimos lo mismo que en las "Votaciones primarias", pero además añadimos la opción de delegación, donde nos saldrá un listado de representantes y podremos seleccionar hasta un máximo de 10, y creamos una restricción de sexos, siendo como máximo 5 hombres y 5 mujeres.

4. **Diferenciar la vista dependiendo de la votación:** Hemos implementado un método en la que recogemos el tipo de votación y según el tipo que sea mostramos 2 preguntas únicamente o 2 preguntas más el listado de elección de delegación.
 
5. **Listar votaciones:** Añadimos una vista, donde un usuario puede ver el listado de las votaciones que tiene asociadas, pudiendo acceder fácilmente a la que desee.

6. **Animaciones:** Hemos implementados distintas animaciones, como el volteo de la carta al seleccionar una respuesta, para indicar que está seleccionada, y volver al voltearla si queremos deseleccionarla. También hemos aplicado una especie de carta que viaja a través de la pantalla una vez realizas la votación correctamente. Y por último hemos implementado mensajes que aparecen en medio de la pantalla tanto si se ha realizado correctamente la votación como si no.

7. **Guía de Usuario:** Hemos desarrollado un botón, donde al pulsarlo aparece una información de que pasos debes seguir para realizar la votación correctamente y que de esta forma no tengas ningún error o si no entiendes algo puedas realizar la votación correctamente.

8. **Traducción de la página:** Hemos implementado un botón donde, al pulsarlo, cambia todo el contenido de la página web a Inglés, menos el título de la votación y los nombres de los alumnos que se puedan seleccionar. Y de la misma forma, si la página web se encuentra en Inglés, al pulsar el botón cambirá a Español.

9. **Unir el sistema del grupo de voting y auth:** Nos encargamos de implementar todas las cosas necesarias que nos solicitó tanto el módulo cabina como el de auth, para que pudiese existir una conexión correcta entre los distintos módulos comprobando que toda la información se mandase correctamente y todo funcionase perfectamente.

10. **Mandar junto al voto sexo, edad y curso:** Configuramos el proyecto para que, al enviar el voto, se enviase también el sexo, edad y curso de la persona que haya realizado la votación, pero que se mandase de manera cifrada, así que también tuvimos que implementar el cifrado para el envío de dichos datos. 

Nuestro subsistema ha estado muy influenciado por "Decide-Full-Guadalfeo-Autenticación", debido a que necesitábamos un login para poder acceder a las votaciones, por lo tanto trabajamos mucho con ellos al principio porque hasta no tener un login, no podíamos empezar a probar bien nuestra implementación.

Por otro lado hemos tenido mucho contacto con "Decide-Full-Guadalfeo-Votaciones", ya que ellos eran los que nos decían cómo debíamos almacenar la información para que ellos pudiesen enviarla y, pidiéndonos así que enviásemos datos como el sexo, edad y curso, nombrada anteriormente, todo esto encriptado, ya que esa era la información que ellos tenían que enviar desde la votación y era la que nosotros debíamos recoger, por lo tanto nos vimos obligados a adaptarnos bastante a las peticiones que ellos nos hacían.

 
### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)(falta meter la propuesta de mejora y los pasos)
Para la realización del proyecto debemos diferenciar entre los distintos aspectos propuestos y el desarrollo de las mismas.

* **Reuniones:** Al comienzo del desarrollo del proyecto se realizaron reuniones para la decisión de los incrementos a implementar y el reparto de los mismos a los diferentes miembros del grupo. En dicha reunión se vieron que incrementos eran viables implementar y cuál era la dificultad de los mismos, decidiendo así en grupo los incrementos finales. Acto seguido decidimos tener reuniones semanales para ver el proceso y evolución de la implementación de cada integrante y plantear posibles dudas o conflictos. Todas estas reuniones se realizaron a través de la plataforma virtual "Discord", debido a la imposibilidad de las reuniones físicas. Además siempre estábamos en constante contacto a través de la plataforma "WhatsApp".

* **Creación de Issues:** Una vez decidimos los incrementos que íbamos a realizar, se llevó a cabo una división de los mismos a los integrantes y todas fueron apuntadas y repartidas a los distintos integrantes dentro de la herramienta "Trello", siendo una herramienta intuitiva y muy utilizada por los integrantes del grupo. Esta era otra forma de ver el proceso de los integrantes y del proyecto en sí sin necesidad de reunirse. La forma de nombrar una tarea sería "id nombre tarea", creándose estas en la sección "Backlog", a las cuales agenciamos subtareas, siendo "id_tarea.id nombre subtarea", siendo estas las asociadas a cada integrante, creándose las mismas en la sección "To Do".

* **Creación de Ramas:** Una vez las tareas fueron asociadas a cada integrante, decidimos realizar una task por cada funcionalidad que fuésemos a implementar, de esta forma el nombre de la task sería "TASKXX_nombre_funcionalidad", siendo creada individualmente por cada miembro del equipo. Todas estas ramas se obtienen a partir de las rama "develop", para no tener errores en la rama "main". Esta asignación de ramas nos será muy útil ya que, al estar dividido por funcionalidades, facilita mucho el acceso al código de una funcionalidad específica si la necesitamos en algún momento. Todas estas ramas se sacan de la rama "develop" como dijimos anteriormente, por lo tanto una vez todas las TASKS con las distintas funcionalidades sean implementadas en "develop" y esta funcione correctamente, esta se implementará realizara un merge a la rama "master", quedando así el proyecto finalizado.

* **Desarrollo de la funcionalidad:**  Una vez comenzada la tarea, esta se debe cambiar en "Trello" a la sección "Doing" y el integrante trabajará individualmente en la misma, o si no es capaz de resolverlo puede pedir ayuda a algún integrante del equipo. Este podrá ir realizando commits a su rama de los avances que vaya consiguiendo hasta la finalización de la misma.

* **Desarrollo "Pull Request":** Una vez implementada la funcionalidad y completada la tarea se realizará un "Pull Request" para realizar un merge de la rama "develop" a la rama "TASKXX_nombre_funcionalidad", para resolver todos los posibles conflictos dentro de nuestra rama y que así no afecte a "develop". Una vez resueltos todos los conflictos, realizaremos "Pull Request" desde la rama "TASKXX_nombre_funcionalidad" a la rama "develop". Si encuentra conflictos o dudas a la hora de realizar "Pull Request" dentro de la rama "develop", podrá solicitar ayuda a los integrantes del grupo para entre todos poder solucionar los conflictos. 

* **Travis-CI:** Travis es un servidor de Integración Continua gratuito asociado a nuestro repositorio de GitHub. Este se aplicará cada vez que alguien realice un push al repositorio, sea la rama que sea. Es un servidor que llevamos aplicando a lo largo de la carrera, que nos permite, sin que el desarrollador pierda tiempo, probar todas las pruebas y comprobar que el sistema funcione correctamente. Si existe algún error nos avisará del mismo, para que podamos resolverlo con rapidez.

* **Codacy:** A través de Travis-CI, se lanza un análisis del código a través de los servidores de Codacy. Este análisis nos proporcionará indicadores útiles como: La cobertura de pruebas del código, posibles errores, bad smells, etc. Que nos permitirán corregir nuestro código si fuese necesario.

* **Heroku:** Heroku es un servicio que nos permite desplegar nuestra aplicación en la nube de forma gratuita, como antes, a través de Travis-CI y los archivos de configuración, este despliegue se produce cada vez que hacemos un push a la rama deploy, y únicamente si los tests han sido exitosos, por lo que no se desplegará si existe algún error.

### Entorno de desarrollo
En nuestro equipo de desarrollo se han utilizado diversos entornos de desarrollo, los cuales vamos a exponer a continuación:

* Hay un integrante del grupo que ha utilizado una máquina virtual para el desarrollo del proyecto, en concreto VirtualBox 6.1 con Ubuntu 20.04 live server, utilizando la versión de Python 3.8.5 como lenguaje y Visual Studio Code para programar.

* El resto de integrantes han realizado una partición en sus dispositivos y han utilizado Ubuntu 20.04 de forma nativa en sus ordenadores, utilizando todos la versión de Python 3.8.5 como lenguaje y Visual Studio Code para programar.

Por otro lado, cada miembro del equipo en su entorno de desarrollo ha tenido que implementar una serie de dependencias para el correcto funcionamiento y despliegue de la aplicación, estas dependencias son las siguientes:

* Django en la versión 2.0
* Pycryptodome en la versión 3.6.6
* Django REST Framework en la versión 3.7.7
* Django Cors Headers en la versión 2.1.0
* Requests en la versión 2.18.4
* Django Filter en la versión 1.1.0
* Pyscopg2 Binary en la versión 2.7.4
* Django REST Swagger en la versión 2.2.0
* Coverage en la versión 4.5.2
* Jsonnet en la versión 0.12.1
* Django Heroku
* Y por último Gunicorn

Todas estas dependencias nos permiten poder trabajar el código y su despliegue en local, y a su vez el desarrollo de pruebas para medir la cobertura de las mismas. Por otra parte nos permite el despliegue en Heroku.

A continuación vamos a explicar todo el proceso de instalación hasta el funcionamiento de nuestro sistema:

Si vamos a trabajar en una máquina virtual debemos descargar la versión de VirtualBox 6.1 y tener la imagen de Ubuntu 20.04 live server. Si por lo contrario, vamos a trabajar de forma nativa, si nuestro sistema no es Ubuntu, debemos realizar una partición en nuestro dispositivo e implementar el sistema operativo Ubuntu 20.04. Una vez realizados estos pasos entramos en nuestra consola y aplicamos los siguientes comandos dentro de una carpeta creada en el escritorio: `sudo apt install git`, acto seguido introducimos `apt install python3-pip`.
* Primero para obtener nuestro proyecto deberás introducir: `git clone https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-General.git`.
* A continuación realizamos un entorno virtual de la siguiente manera `python3 -m env nombreEntorno`.
* Una vez creado debemos entrar en el mismo realizando `source nombreEntorno/bin/activate`, y una vez dentro acceder a la carpeta donde se encuentra nuestro repositorio aplicando `cd Decide-Full-GuadalFeo_General`.
* Acto seguido debemos instalar todas las dependencias nombradas anteriormente, mediante el comando `pip install -r requirements.txt`.
* Una vez aplicado todo esto debemos realizar `pip install postgres` para poder crear nuestro usuario y base de datos asociada.
* A continuación aplicamos `sudo su - postgres`.
* Para crear a nuestro usuario escribimos `psql -c "create user decide with password 'decide'"`, creando así nuestro usuario.
* A continuación `psql -c "create database decide owner decide"`, para crear la base de datos asociada a nuestro usuario.
* Por último escribimos `exit` para salir de postgres.

* Acto seguido debemos hacer `cd decide` y debemos crear un documento llamado **local_settings.py** donde debemos introducir este código:

ALLOWED_HOSTS = ["*"]

MODULES = [
   'authentication',
    'base',
   'booth',
    'census',
    'mixnet',
    'postproc',
    'store',
    'visualizer',
    'voting',
]

APIS = {
    'authentication': 'http://localhost:8000',
    'base': 'http://localhost:8000',
    'booth': 'http://localhost:8000',
    'census': 'http://localhost:8000',
    'mixnet': 'http://localhost:8000',
    'postproc': 'http://localhost:8000',
    'store': 'http://localhost:8000',
    'visualizer': 'http://localhost:8000',
    'voting': 'http://localhost:8000',
}

BASEURL = 'http://localhost:8000'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'decide',
        'USER': 'decide',
        'PASSWORD': 'decide',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}

KEYBITS = 256


* A continuación debemos hacer `./manage.py makemigrations` para crear todas las migraciones necesarias para el funcionamiento del proyecto.
* Ahora realizamos `./manage.py migrate` para realizar todas las migraciones necesarias a nuestra base de datos.
* A continuación, para acceder a la parte de admin de la aplicación y poder crear usuarios debemos realizar `./manage.py createsuperuser`, y completamos todos los campos
* Y por último, para el despliegue de la aplicación aplicamos `./manage.py runserver`, sin embargo, si estamos en máquina virtual debemos escribir `./manage.py runserver 0.0.0.0:8000`. Esta se desplegará en [http://localhost:8000](http:/localhost:8000), teniendo así la aplicación corriendo, y cada vez que queramos ejecutar la aplicación  debemos aplicar dicho comando.

### Gestión de incidencias
En esta apartado describiremos el proceso de gestión de incidencias, tanto las internas del equipo de desarrollo como las externas que se produzcan por petición de otro equipo o del cliente del sistema. También definiremos el proceso de gestión de “issues” o tareas por tener un tratamiento similar a través de la herramienta “Trello”.

**Incidencias Internas:**
Como procedimiento común a todas las incidencias se establece que serán comunicadas de forma breve al equipo a través de los medios de comunicación convenientes. Tras esto se procede a su asignación al miembro más adecuado para su correcta resolución y  depuración, ya sea por experiencia en esa funcionalidad o por disponibilidad en cuanto a carga de trabajo pendiente.

Además de esto consideramos varios procesos de gestión de incidencias en función de la gravedad de la incidencia.

* Incidencia grave: consideramos grave como incidencias que impiden el uso de una funcionalidad o la continuidad de la implementación de otra.
* Proceso: Se utilizará Trello para registrar las incidencias siguiendo el formato de incidencia establecido. Se gestionará como una tarea más de un Tablero Kanban, pasando por lo estados To Do, Doing, Review y Done.

* Incidencia moderada: gravedad moderada implica un comportamiento no ideal que dificulta el uso o la implementación de otra funcionalidad.
* Proceso: Se comunicará al equipo y el desarrollador más experimentado en la funcionalidad donde surgió la incidencia decidirá si es necesario registrarla o tratarla como una incidencia leve.

* Incidencia leve: bugs localizados, errores de estilo y visualización, cambios que requieran poco trabajo para ser solucionados.
* Proceso: se comunicará al miembro responsable de la funcionalidad donde surgió la incidencia para que lo gestione. No es necesario registrarla.

* Incidencia externa: pueden ser de cualquier tipo de gravedad pero estos dependen de la integración con otro módulo distinto al nuestro.
* Proceso: se realizará el mismo proceso que en las otras incidencias en función de la gravedad considerada y se informará a uno de los representantes del equipo para que se la comunique al equipo responsable del módulo afectado.

![image](https://user-images.githubusercontent.com/56033933/104839897-80a40800-58c4-11eb-823f-826ff0dee9c9.png)

**Incidencias externas:.**
Consideramos incidencias externas aquellas que surgen fuera de nuestro equipo de desarollo, ya sea desde los equipos responsables de otros módulos o del cliente del sistema.
El procedimiento es similar al de las incidencias externas a excepción de algunos detalles:
Todas las incidencias registradas deben ser etiquetadas también como “Integración” si surgen de la incompatibilidad con otros módulos o como “Peticiones” si surgen del cliente.
Todas las incidencias externas deben ser comunicadas a los representantes del equipo para gestionar la comunicación con los otros módulos correctamente.    

![image](https://user-images.githubusercontent.com/56033933/104839973-e7c1bc80-58c4-11eb-8bc3-f0858aacd85b.png)
 
**Tareas:**
Para la gestión de las tareas se utiliza un modelo de tablero Kanban a través de la herramienta Trello, con una distribución típica de columnas de nombre “Backlog”, “To Do”, “Doing”, “Review” y “Done”.
* “Backlog”: se utiliza como punto de referencia de los incrementos pues contiene el equivalente a las tareas épicas de Scrum. 
* “Done”: todas las subtareas definidas a raíz de las épicas comienzan aquí y solo pasan al siguiente estado cuando el usuario asignado a esa tarea comienza con su implementación.
* “Doing”: una tarea en esta columna quiere decir que está siendo desarrollada actualmente, en el momento en que se termina debe pasar inmediatamente a “Review” para no entorpecer la visión general del estado del proyecto. También puede pasar a “Review” si la tarea está bloqueada, tanto por dependencias con otras o por incapacidad del desarrollador.
* “Review”: las tareas en este estado tienen dos opciones, volver al estado anterior si se considera que no ha cumplido la funcionalidad establecida o pasar al estado “Done” si el equipo o el encargado de revisar dicha tarea considera que cumple correctamente lo esperado.
* “Done”: este es el estado final, representa una tarea terminada, revisada y aprobada. En caso de que sea necesario cambiar algo relacionado con una tarea en “Done” debería crearse otra tarea asociada a ésta pero en ningún caso cambiarla a un estado previo.

![image](https://user-images.githubusercontent.com/56033933/104839760-8c42ff00-58c3-11eb-9bda-462c61107caf.png)

# Gestión del código fuente (1500 palabras)
**Organización Decide-Full-Guadalfeo:**
Una clara organización del código fuente es vital para el desarrollo del proyecto, ya que somos parte de un grupo bastante amplio, compuesto de un total de 22 personas, por lo que es necesario una herramienta de compartición de código, en la que todos los integrantes de cada grupo de trabajo sean capaces de, al menos, poder estar al día de las operaciones realizadas por los demás grupos. Por ello, entre todos los grupos hemos acordado usar Git, una de las herramientas más populares de compartición de código, para la gestión del código fuente.

**Repositorio central**
Usaremos una estructura con un repositorio central para todos los grupos, en el que solo se añaden los cambios completamente funcionales que tienen los grupos al final de cada iteración, en una reunión conjunta en la que debería haber integrantes de todos los grupos de trabajo.
En esta reunión cada uno de los subgrupos añade su versión más funcional y a priori sin errores a una rama nueva, y desde ahí mergearán por turnos en la rama principal del repositorio
 A parte de eso los únicos cambios que se deben realizar son los denominados hotfixes, arreglos de errores en el código que se han detectado al integrar los elementos; y los  cambios menores en el código, para los que el repositorio tiene una rama reservada para cada grupo de trabajo, aunque se recomienda evitar estos cambios por seguridad del repositorio.
A partir de este repositorio central llamado Decide-full-guadalfeo-general se crea un repositorio correspondiente a cada uno de los subgrupos(Autentificación, Cabina, visualización y votación) donde se realizará todo el grueso de las modificaciones

**Nuestro repositorio, Decide-Full-Guadalfeo-Cabina:**
Centrándonos en nuestro repositorio, hemos seguido la metodología de trabajo GitFlow, 
 y  una estructura basada en tareas, correspondientes a cada una de las funcionalidades, a la hora de dividirnos todo lo que tengamos que hacer. Lo que vamos a hacer es que cada vez que se crea una nueva tarea, se crea una rama para esta, y es exclusiva para la funcionalidad a implementar. Al acabarla, se integrará en develop.

**Ramas importantes:**
En estas ramas está el código funcional del repositorio, y no es conveniente escribir sobre ellas directamente, si no estrictamente necesario:
-Develop: todas las ramas anteriormente mencionadas se van introduciendo en esta rama, ya que es la que contiene todas las features terminadas hasta el momento.
-Main: Esta rama se usará cuando sea necesario guardar el código funcional, hacer una release o alguna reunión sobre el código. En esta se guardará una copia de todo el código que consideremos que funciona perfectamente.
-Develop-Tests: en esta rama introduciremos todos los tests que vayamos añadiendo, tanto pruebas de modelo como pruebas de vista realizadas con selenium como pruebas de carga, y se añadirá a main cuando se crea conveniente.

**Funcionalidades y branches:**
Como hemos dicho, cada tarea está asociada a una rama, donde se trabajará de forma aislada y segura del resto del proyecto.Para ello, vamos a utilizar el sistema de branching de Git, en el que cada una de las tareas tendrá una rama de nombre “TaskXX_tarea” donde xx y nombreTarea están formados por el número y el título que tiene dicha tarea en las issues.

Para crear una rama es necesario saber de antemano qué tareas vas a realizar en esta, y es conveniente que esa tarea esté registrada en las issues, aunque no hay problema en crear ramas para solución de errores o cambios de última hora que no aparezcan en los issues.
Un ejemplo de una rama es task15_css_fix, que se puede ver en el siguiente enlace:
https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina/tree/task10_sendVotingAnimation
Como se puede ver en esta rama completada, refiere a la issue “Crear animación voto enviado correctamente votación primaria” Correspondiente a la issue número 8, y se puede ver en este [enlace](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina/issues/8)

Al finalizar cada tarea,se creará una pull request en su rama en develop, en la que se hará un merge en esta rama. Recuerde que hay que tener mucho cuidado al hacer merge por si existen conflictos con cambios realizados por otros participantes del proyecto. Si alguien tiene dudas al hacer merge que no dude en pedir ayuda a los demás participantes para solucionar estos conflictos.
Un ejemplo de pull request realizada y mergeada sería el siguiente:
https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina/pull/63
Finalmente se comprobará que funciona sin problemas en conjunto con el resto del código existente en develop

**Commits:**
Nuestra prioridad es mantener siempre el código lo más actualizado posible, y por esta razón creemos necesario hacer continuamente commits del código, y hemos decidido que hay que hacer al menos uno al final de cada día de trabajo.
Además, se pueden realizar commits en cualquier momento si el desarrollador piensa que ha terminado alguna tarea o simplemente quiere mostrar sus avances. 
Por otro lado, a la hora de hacer el texto de los commits las únicas restricciones que ponemos son buscar la mayor brevedad del texto y que el texto tenga que ver con los cambios realizados. Un par de ejemplos de commits bien realizados son:
En el [primer enlace](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina/commit/fb804c8754bebf8af37b32de1d8d6710875efab7) hay un un commit con un texto muy breve que explica que ha terminado la funcionalidad.
El [segundo enlace](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina/commit/b8f22addc8ebfbb6629d87d45878f5e4d5e234c5) es un commit en el que se realiza un avance en el css del código.
Lo más conveniente es que el texto esté compuesto por un par de palabras que describan el cambio realizado. En principio no hay restricciones de lenguaje, aunque es preferible que sea en español o inglés para mejor comprensión, además de evitar las palabras malsonantes.

**¿Qué hacer si surgen errores o problemas en develop o main?:**
Además de lo explicado en la gestión de incidencias, se presentan dos posibilidades: una de ellas es solucionar el error creando una nueva rama desde main(la más recomendable) y otra es revertir el merge, aunque esta segunda opción puede dar lugar a dificultades de acceso al código de la rama anteriormente creada. Por esta razón vemos conveniente no eliminar las ramas hasta que no se esté completamente seguro de que dicha rama no será usada en el futuro. Nunca hay que olvidar que si es necesario se puede convocar una reunión urgente para solucionar este tipo de problemas. Lo más importante es que el código fuente esté lo más actualizado posible y sin errores, sobre todo en las ramas main y develop


# Gestión de la construcción e integración continua

La gestión de la construcción e integración continua es fundamental para que el desarrollo de código sea lo más **eficiente** posible, permitiendo que el desarrollador se centre en producir y obtener resultados, relegando la construcción, integración y despliegue del código en un proceso automatizado, ahorrándole gran cantidad de tiempo cada vez que genera un incremento.
A su vez, también es responsable de que la probabilidad de que pasen desapercibidos **errores** no detectados en fases tempranas del desarrollo que provoquen grandes retrasos y problemas más adelante sea la mínima posible. Esto es aún más importante, si cabe, en equipos grandes de desarrollo, donde la integración de los componentes que forman el programa es compleja. Es por ello que surge la necesidad de automatizar en lo máximo posible este apartado.
Se decidió que cada grupo que compone Decide-Full-Guadalfeo llevará su propia gestión de integración, ya que de esta manera el proceso de aprendizaje es más cercano a cada miembro. No obstante, el proyecto debe funcionar como un todo, por lo que en todo momento si se ha introducido un cambio o dependencia que afecte al conjunto del proyecto, este es notificado e integrado. La integración del código fuente se realizó como se describe en su apartado correspondiente.

A la hora de definir que es la construcción de un software, nos encontramos los siguientes procesos:
1. **Gestión de dependencias:** La tarea de coordinar y proporcionar las librerías o paquetes que el código usará. Es muy importante que todos los desarrolladores utilicen las mismas versiones para evitar posibles conflictos. En nuestro proyecto, se utilizó un entorno virtual de Python, [venv](https://docs.python.org/3/tutorial/venv.html), para aislar las dependencias del proyecto del resto de librerías que cada uno tuviese en su equipo. A su vez, existe un fichero *‘requeriments.txt’* donde se indican todas las librerías necesarias (y sus versiones si fuese preciso) que necesita el proyecto. Estas se instalarán mediante el gestor de paquetes de Python **pip**. También se han proporcionado diversos archivos en la carpeta **“docker”**, que permiten ejecutar la aplicación desde una imagen independiente al sistema operativo host, con el comando *‘docker-compose up’* desde dicha carpeta. De esta forma, si algún desarrollador lo desea, puede ejecutar el proyecto de manera totalmente independiente a su configuración local.
2. **Empaquetado:** Es el proceso de compilar el código junto a todas sus dependencias, es decir, transformarlo en lenguaje maquina para que el procesador pueda ejecutarlo. El proyecto esta basado en Django, un Framework web basado en Python. Este lenguaje, al ser [interpretado](https://es.wikipedia.org/wiki/Int%C3%A9rprete_(inform%C3%A1tica)#:~:text=Muchos%20lenguajes%20se%20han%20implementado,libremente%20c%C3%B3digo%20interpretado%20y%20compilado.), no necesita de compilación, y todas las dependencias se incluyen a través de los imports de manera automática, por lo que no será necesario de un esfuerzo por nuestra parte o del proceso para llevar a cabo esta parte. No obstante, podríamos incluir en este proceso de la configuración de otras dependencias como la base de datos. Para ello, en local se utilizará el archivo *‘local_settings’*, que se encargará de establecer esta configuración, mientras que en otros entornos se explicará más adelante.
3. **Versionado:** El versionado es útil, como se dijo anteriormente, para que no surjan conflictos entre programas dependientes. El versionado de nuestro proyecto viene definido en el apartado de gestión del código fuente.

La **integración** es el proceso de unificar código desarrollado de manera independiente para que funcione como uno solo. La manera más simple de hacerlo es que cada parte se desarrolle de manera autónoma, y cuando estén terminadas, integrarlas de forma manual. Normalmente, este proceso (Integración por fases) dará lugar a una gran cantidad de errores de integración que serían fáciles de identificar y resolver en periodos tempranos de la vida del proyecto, pero de una gran dificultad al final de esta.
Es por esto, y los motivos enunciados al principio de este apartado, por lo que cada vez más la **Integración continua** está más extendida y recomendada. Se basa en que la integración se ha de realizar desde el principio, y con los siguientes preceptos:
1. Un solo repositorio del código, de esta manera todo es accesible, y los cambios de cada parte se afectan unos a otros.
2. Debe ser automático, para que siempre se produzca y no quite tiempo de desarrollo.
3. Se deben desarrollar pruebas que se ejecuten en cada build, para comprobar que todo el sistema sigue funcionando con los cambios introducidos.
4. El entorno de pruebas debe ser lo más parecido posible al entorno de despliegue real, para que estas sean lo más fieles posibles y no se encuentren problemas inesperados.
5. Establecer la automatización del despliegue cuando sea necesario.

En resumen, cuando un desarrollador haya realizado un incremento funcional, hará un commit al repositorio central. Después, el servidor de integración continua será consciente de este commit, y realizará lo que se conoce como un **“build”** con este nuevo código. Esta build dependerá de las instrucciones que reciba, pero normalmente será:
1. Preparar el entorno para ejecutar el proyecto
2. Realizar la instalación y compilación (si fuese necesario) de todo el código y sus dependencias.
3. Ejecutar las pruebas.
4. Desplegar el proyecto si así estuviese indicado.

Todo el proceso de integración continua se puede visualizar de manera resumida en la Figura X.

![Integración Continua](https://xurxodev.com/content/images/2016/02/Continuous-Integration.png)
*Figura X*

En nuestro equipo se utilizaron las siguientes técnicas y herramientas:
1. El **repositorio central de código** está presente en **GitHub**, donde los desarrolladores realizarán los commits y obtendrán el código fuente y otros artefactos, como el servidor de integración continua. En este repositorio no se incluirán aquellos archivos que solo se usen para la configuración del entorno local, ya que depende de cada desarrollador y podría generar conflictos. Para ello se utiliza el archivo *“.gitignore”*, donde se establece que debe ser ignorado por git, como por ejemplo el ya mencionado *‘local_settings.py’*.
2. **El servidor de integración continua** será proporcionado por **Travis CI**, que estará vinculado con el repositorio de GitHub, y en el momento que detecte un cambio ejecutará una build de manera automática. Esta build dependerá de los archivos *“travis_local_settings”* y *‘travis.yml’*, que contendrá las instrucciones que debe seguir. Entre ellas, por ejemplo, la configuración del entorno, la instalación de las dependencias necesarias, la ejecución de pruebas, etc., como se puede ver en la imagen X. Si todo el **proceso** es correcto, la **build** será **exitosa**, pero si falla alguna prueba o no se ha podido realizar algún comando, la build habrá **fallado**. Todo esto será notificado al desarrollador a través de correo electrónico, y también podrá consultarse en el commit correspondiente en GitHub. Cabe mencionar que durante parte del desarrollo no se utilizó Travis ya que se agotaron los créditos gratuitos del proyecto, por lo que tuvimos que migrar a Travis .org, la versión gratuita.
3. De manera adicional, al ejecutar las pruebas se generará un archivo con la cobertura de estas, y entre otra información será enviado a un servidor de **Codacy**, que analizará la cobertura y calidad del código de manera automática.
4. Por último, si esta build pertenece a la Branch **“deploy”**, se desplegará en **Heroku** la aplicación. Para ello, Travis realizará un comando que ejecutará en Heroku el proceso de despliegue. En este Heroku trae el código de GitHub de la rama correspondiente, y desplegará según las instrucciones disponibles en *“Procfile”*, *“runtime.txt”*, y el apartado correspondiente a Heroku en *"settings.py"*. Por ejemplo, en Procfile indicamos que debe cargar la base de datos con datos de prueba proporcionados, de esta manera podrá ser probada inmediatamente. Este proceso solo ocurrirá si la build es exitosa, por lo que no se desplegará en caso de que las pruebas no sean superadas.

Cabe mencionar que el archivo *“settings.py”* que establece la configuración base del proyecto, pero que algunas de sus propiedades serán sobrescritas por *“local_settings.py”* o *“travis_local_settings.py”*, según corresponda.

De esta manera, nos aseguramos de que la calidad e integridad del código sea satisfactoria, y nos permite definir los siguientes **indicadores** para decidir si mergear una rama con el resto del código:
1. Si la build es satisfactoria, por lo que han pasado exitosamente todas las pruebas definidas.
2. La cantidad de pruebas que se hayan introducido, así como las horas de trabajo realizadas respecto a lo estimado.
3. El coverage obtenido por Codacy. Si este baja, son necesarias realizar más pruebas del nuevo código introducido. Se ha tenido en cuenta que este es bajo inicialmente ya que analiza todo el código, no solo nuestro subsistema.
4. La complejidad obtenida por Codacy. Si esta aumenta, se estudiará si es necesario tal grado de complejidad para el requisito implementado.
5. La cantidad de problemas detectados por Codacy. Se analizarán los nuevos problemas que surjan y su grado de peligrosidad con respecto al proyecto.

# Gestión de liberaciones, despliegue y entregas 
 

Llega un momento en el que hay que mostrar los avances realizados a lo largo de todo el sprint, además de desplegar el proyecto para que el público pueda acceder a este. Para ello definimos estos procesos que se realizarán al final del sprint: 

 

### Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto 

Para esta tarea, utilizaremos el método recomendado por GitFlow que consiste en crear una rama llamada “release” con la versión completa de main y desde esa rama publicar los cambios realizados. Dicha rama está en este enlace (https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina/tree/release) 

Para crear las releases se seguirá la siguiente nomenclatura: release-XX.XX donde XX.XX es el número de la release realizada y el hotfix de esta, por ejemplo, release-01.03 

En la descripción es necesario decir qué avances se han realizado en el proyecto desde la última release, además de la licencia empleada para la creación del proyecto. Es conveniente que todos los integrantes del grupo participen en la creación de la release para que puedan dar la información de los avances que ha hecho cada miembro. 

En cuanto a la elección de la licencia software, nos hemos decantado por la licencia GNU Affero General Public License 3.0 (AGPL-3.0). La justificación de nuestra elección es que buscábamos una licencia poco restrictiva, como pueden ser las GPL o copyleft, ya que, al ser un proyecto académico y tenemos poca experiencia, queremos acceder a la mayor información del código fuente posible, sin tener esas restricciones que podrían darnos problemas. Además, no tenemos la necesidad de usar las licencias BSD para proteger nuestro propio código. 

En cuanto a la elección de la licencia AGPL-3.0 en particular, el proyecto base "Decide" que utilizamos como base ya disponía de esta, así que decidimos continuar con la misma. 

Esta licencia busca proteger a las personas que creen un servicio en la red y publiquen su código, de manera que si otra persona publica un servicio basado en ese código esté obligada a publicar también sus fuentes, y no se pueda aprovechar sobre el servicio inicial; si se realiza una mejora, se tiene que compartir con la comunidad. 

Proceso definido para el despliegue 

Cuando está realizado el release, procederemos a hacer el despliegue del proyecto. Para esta tarea, usaremos heroku para desplegar el contenido que tengamos en la release del proyecto. Esto se realizará desde travis, donde al final de la realización de los tests se añada este código en el build config: 

`"deploy": [ { "provider": "heroku", "strategy": "git", "app": "decide-full-guadalfeo-cabina", "api_key": "$HEROKU_AUTH_TOKEN", "run": [ "cd decide && python ./manage.py flush && python ./manage.py loaddata db_heroku.json" ], "on": { "branch": [ "deploy" ] } } ] `

También,usaremos Codacy para comprobar el coverage del proyecto y finalmente se lanza en el travis para el lanzamiento del fichero de pruebas y el despliegue del proyecto en heroku. 

Además, vamos a usar Docker para el despliegue del proyecto. Usando docker-compose up crearemos los contenedores y lanzaremos la aplicación. 


Proceso definido para las entregas 

Finalmente, el proyecto se debe entregar para su posterior revisión y corrección, por lo que se debe seguir este proceso para que la entrega quede lo más clara y precisa posible.  

En primer lugar, hay que revisar que el proyecto tiene las incorporaciones de todos los grupos, lo que conlleva la necesidad de hacer una reunión de organización en la que se comprueba que todos los elementos de los distintos grupos funcionen correctamente y en concordancia con los demás elementos. Para ello, se usa el repositorio general, en el que se añaden todos los elementos de los demás repositorios.  

Una vez este toda esa parte completada, se podría decir que el código fuente está listo para la entrega, siempre y cuando no hubiera errores en la fase anterior. Cada grupo sube el contenido del repositorio general y realiza el release, como se explicó anteriormente.  

Con el código fuente ya enviado, se comprobará que los aspectos de despliegue, mostrado anteriormente también, se revisaran y, si funcionan correctamente se incluirán en la documentación del proyecto. Luego, el diario del equipo, la documentación y la wiki del proyecto se revisarán para comprobar que no ha ocurrido ninguna dificultad en la creación de los mismos, y que todo lo que está escrito en esta se ha cumplido. 

 Posteriormente se realizará el video de presentación del proyecto, donde explicaremos tanto el código fuente como el resto del proyecto realizado para que los correctores tengan una guía rápida de cómo funciona.  

Finalmente se realizará en la entrega de los documentos, que como el profesorado indica en la wiki de la asignatura se realizará en la enseñanza virtual antes del 18 de enero de 2021 a las 10:00 horas, si este entregable no se envía antes de esa fecha y hora prevista, se considerará como no enviado. 

Política de nombrado e identificación de los entregables 

 El contenido del entregable está dividido en 3 partes, cada una nombrada de la manera aquí indicada para que no haya confusión por parte de los correctores: 

* Presentación del proyecto: La grabación del vídeo de unos 10 minutos en el que se explica cómo funciona el proyecto y se hace una guía de uso de la página web. El nombre será:(XXXXXX) 

* Código fuente: Todo el código creado para el entregable, enviado en formato .zip y de nombre (XXXX.zip) 

* la documentación: escrita como readme.txt, que da información sobre lo escrito y un enlace a la wiki del código en github, que contendrá el acta de constitución con los objetivos, bases, riesgos y resolución de conflictos; diario del equipo, con la información a cerca de todas las actas de reunión que ha tenido el equipo; el modelo de portada, con los enlaces importantes y miembros del equipo; y documento del proyecto con toda la información acerca del mismo  
##  Ejercicio de propuesta de cambio
En este apartado se simulará el proceso seguido para la implementación de un incremento o solicitud de cambio. Concretamente planteamos una solicitud que consiste en actualizar la información mostrada en las tarjetas de los candidatos en cabina votaciones.\
El cambio consistiría en mostrar el género del candidato y se necesitaría coger el dato del género del candidato (backend), mostrarlo en la tarjeta (html y react para la traducción) con un color distinto (css).

Podemos identificar tres fases en la implementación de un incremento:
### Preparación
* Para empezar registraremos la solicitud de cambio en Trello. Utilizaremos una plantilla similar a las del resto de incrementos pero con la etiqueta correspondiente a Peticiones.\ 

![image](https://user-images.githubusercontent.com/56033933/104856163-41e86f00-5911-11eb-9cbd-a4350bec0004.png)

* Será creada en la columna "To Do".\
TRELLO COLUMNAS\
* A continuación crearemos una nueva branch desde develop con el nombre taskXX_nombre_tarea. En este caso sería algo como task13_actualizar_tarjetas_genero.\

![image](https://user-images.githubusercontent.com/56033933/104856178-56c50280-5911-11eb-8db1-4a62e3e00a72.png)

* Clonamos el repositorio a nuestro dispositivo con:`git clone https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina.git` \
* Abrimos la carpeta creada con Visual Studio Code y cambiamos la branch actual a la branch que acabamos de crear. \
![image](https://user-images.githubusercontent.com/56033933/104856195-72c8a400-5911-11eb-9892-1ab767a32e70.png)

Ya estaría todo listo para empezar a trabajar en la implementación del incremento.

### Implementación
Movemos la tarjeta creada en Trello a la columna "Doing" y volvemos a Visual Studio Code.
En la terminal de VsCode:
* Activamos el entorno python: `source egc/bin/activate`
* Cambiamos a la carpeta que contiene manage.py: `cd Decide-Full-Guadalfeo-Cabina/decide/`
* Inicializamos nuestro proyecto en local: `./manage.py runserver`

En este incremento podemos definir un orden a la hora de implementar el incremento que consistiría en:
Back-end, procesamiento de datos. Suele estar en los archivos ".js", en este caso "Voting.js".
- Recoger la información sobre el género del candidato
Front-end, html. Se trata como return de los archivos ".js", este caso también es en "Voting.js"
- Mostrar en la vista y definir clase propia
-Front-end, css. Tenemos asociado un archivo ".css" por cada ".js" para tratar temas de estilo.
- Definir estilo propio de esa clase
- Front-end, traducción. Se implementa en los archivos ".js"
En "App.js"definimos los valores en ambos idiomas y en "Voting.js" los recogemos.

### Integración y revisión
* Movemos la tarjeta creada en Trello a la columna "Review".
* Guardamos todos los cambios realizados y hacemos un push de nuestra branch actual al repositorio.
* En nuestro repositorio GitHub creamos una nueva "Pull Request" para mergear la rama develop en nuestra rama task13_actualizar_tarjetas_genero. Arreglamos los posibles errores y conflictos de mergeo y comprobamos de nuevo que todo funcione correctamente. 
* Si surgiera algún fallo se arreglaría en local en la rama task13_actualizar_tarjetas_genero y solo entonces se crearía una "Pull Request" a develop. Hacemos este mergeo previo para asegurarnos de que todos los errores y conflictos que suceden son tratados fuera de develop.
* Con esta segunda "Pull Request" creada con el código de nuestra rama integrado en el de develop hacemos un merge a develop y ya estaría terminado el incremento.
* Por último, se mueve la tarjeta de Trello a la columna "Done".

### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega