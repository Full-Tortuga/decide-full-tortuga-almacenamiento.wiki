# Nombre del proyecto: decide-full-tortuga-4

- Grupo 3
- Curso escolar: 2021/2022
- Asignatura: Evolución y gestión de la configuración

# Miembros del equipo y su implicación en una escala del 1 al 10:
| Miembro  | Implicación |
| ------------- | ------------- |
| [Castroviejo Naranjo, Daniel](https://github.com/dancasnar1)  | 10  |
| [Martínez Fernández, Javier](https://github.com/Javitoox)  | 10  |
| [Muñoz España, Manuel](https://github.com/manmunesp12)  | 10  |
| [Muñoz Heredia, Daniel](https://github.com/NoSoyDani)  | 10  |
| [Vilariño Mayo, Javier](https://github.com/javivm17)  | 10  |
| [Yugsi Yugsi, Evelyn Gisele](https://github.com/eveyugyug)  | 10  |

# Enlaces de interés
- Repositorio general: [Full-Tortuga](https://github.com/Full-Tortuga)
- [Repositorio del código](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento)
- Sistema desplegado:
   - [Backend de la aplicación](https://decide-full-tortuga-4.herokuapp.com/)
   - [Frontend de la aplicación](https://decide-full-tortuga-front.herokuapp.com/)
# Apartados del documento
## Indicadores del proyecto
| Miembro  | Horas | Commits | LoC | Test | Issues | Incremento
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| [Castroviejo Naranjo, Daniel](https://github.com/dancasnar1)  | 65  | 30 | 290 | 4 | [15](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento/projects/1?card_filter_query=assignee%3Adancasnar1)| Se ha implementado la funcionalidad que permite realizar la edición de un voto ya realizado por un usuario y se completó la tarea de la generación automática de backups.|
| [Martínez Fernández, Javier](https://github.com/Javitoox)  | 80  |  79 | 600 aprox | 12 | [18](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento/projects/1?card_filter_query=assignee%3Ajavitoox)| Se ha realizado la configuración y estructuración del proyecto decide con el proyecto de React decide_panel, así como la implementación de las tablas usadas en el panel de control de React, la vista de votaciones en tiempo real modificando para ello modelos y vistas del proyecto django de decide para mostrar la nueva información relacionada con el censo, los mensajes de error mostrados en caso de que el panel de control no pueda conectarse con el proyecto django de decide, la vista inicial de prueba de conexión y el menú de navegación. Por otro lado, se han realizado tests e2e con la tecnología cypress para el panel de control implementado con React. Se ha realizado la integración continua con github actions para automatizar la comprobación de los tests de React mostrando un fichero de coverage integrado con codacy, la integración continua del sistema completo para el despliegue del sistema en heroku y la integración continua para automatizar la generación de releases. |
| [Muñoz España, Manuel](https://github.com/manmunesp12)  | 67  | 29 | 290 | 4 | [15](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento/projects/1?card_filter_query=assignee%3Amanmunesp12)| Se ha implementado la funcionalidad que permite realizar la edición de un voto ya realizado por un usuario y se completó la tarea de la generación automática de backups.|
| [Muñoz Heredia, Daniel](https://github.com/NoSoyDani)  | 66  | 25 | 420 aprox | 6 | [10](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento/projects/1?card_filter_query=assignee%3Anosoydani)| Se ha implementado la funcionalidad que permite en la sección 'Votos' del panel de administración consultar todas las votaciones en tiempo real, así como, visualizar su resultado en caso de que ya se haya realizado el tally de la misma, dicha funcionalidad ha requerido la adición de una nueva consulta en la API. Por otro lado, se ha realizado un gráfico de tipo tarta que permite ver la proporción de los votos de una votación. |
| [Vilariño Mayo, Javier](https://github.com/javivm17)  | 78  | 31 | 861 | 5 | [18](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento/projects/1?card_filter_query=assignee%3Ajavivm17) | Se ha realizado la migración de la base de datos a MongoDB, se implementó la posibilidad de generar copias de seguridad de la base datos creada y se implementó el frontend de dicha funcionalidad. Se realizó el frontend correspondiente para la posibilidad de generar una copia de seguridad.|
| [Yugsi Yugsi, Evelyn Gisele](https://github.com/eveyugyug)  | 73  | 26 | 430 aprox | 4 | [16](https://github.com/Full-Tortuga/decide-full-tortuga-almacenamiento/projects/1?card_filter_query=assignee%3Aeveyugyug) | Se ha realizado la migración de la base de datos a MongoDB, se implementó la posibilidad de generar copias de seguridad de la base datos creada y se implementó el frontend de dicha funcionalidad. Se realizó la parte de backend correspondiente para poder restaurar una copia de seguridad ya existente.|
| **TOTAL**  | 429  | 220| 2891 aprox | 35 | 90| |

**Este número de commits y líneas de códigos son solamente una estimación, ya que algunos de los componentes del grupo han utilizado la técnica de pair programming, añadiendo como coautor al otro componente y también una componente del grupo ha usado más de un usuario que no aparece en la página de GitHub.**

## Integración con otros equipos
- [decide-full-tortuga-1](https://github.com/Full-Tortuga/decide-full-tortuga-admin): se proporcionó una nueva base de datos a la cual este módulo debió adherirse.
- [decide-full-tortuga-2](https://github.com/Full-Tortuga/decide-full-tortuga-visualizacion): este grupo implementó diferentes tipos de votación además de editar el modelo de Census. Tuvimos que adaptarnos al nuevo modelo de Census y adaptar nuestras funcionalidades y código ya que nosotros también modificamos dicho modelo. De igual forma, se integró la edición del voto para los mismos.
- [decide-full-tortuga-3](https://github.com/Full-Tortuga/decide-full-tortuga-autenticacion): se proporcionó una nueva base de datos a la cual este módulo debió adherirse.

En el repositorio general tuvo lugar la integración de todos los módulos, donde tras la resolución de conflictos se incorporaron todas las nuevas funcionalidades implementadas por los distintos grupos. Finalmente, nuestro grupo realizó el workflow correspondiente para la implementación de la integración continua y también se integró Codacy en dicho workflow para asegurar la calidad de código.
## Resumen ejecutivo

Nuestro trabajo se ha centrado en mejorar la parte de almacenamiento de votos del sistema de votación creado en Decide, hemos mejorado este sistema de la siguiente forma: 

1) En primer lugar hemos permitido que la edición de voto se haga de una forma más óptima ya que, en un principio machacaba el voto anterior y no trabajaba de manera directa con los votos, ahora el sistema encuentra en los votos si ese usuario ha votado y si quiere votar otra vez, eliminara el voto registrado y almacenará el nuevo.

2) Hemos implementado una base de datos no relacional, en este caso MongoDB. Como consecuencia se ha eliminado la base de datos anterior que tenía el sistema por defecto que se trataba de PostgresQL.

3) Hemos implementado mediante React un panel de control donde aparece la información en tiempo real relacionada con las votaciones y los votos, además de un apartado donde vemos una gráfica donde muestra el porcentaje estadístico de las opciones escogidas en una votación. Además, se han realizado modificaciones en el apartado del censo para poder mostrar correctamente estos datos y funcionalidades adicionales.

4) Hemos implementado la generación de Backups o copias de segurad de forma manual o automática mediante la creación de un nuevo módulo en el cual se han creado los métodos correspondientes para la generación o restauración de Backups en la base de datos.

Para realizar un seguimiento y control del proyecto se ha utilizado la herramienta Github donde en el tablero CANVAS se definían las tareas y se podía seguir el flujo de trabajo de cada tarea en 4 estados distintos: To do, In progress, Review y Done. Estas tareas debían tener asignadas unas etiquetas que definimos al principio del proyecto los miembros y se distinguían entre: una y otra, también debían tener asignados uno o varios miembros del proyecto que se encargarían de realizar dicha tarea. Para las tareas que se encontraban en Review se hacía una reunión grupal para verificar si esa funcionalidad estaba bien implementada y se mergeaba a la rama main. Para el desarrollo del código se ha utilizado la herramienta de Visual Studio Code. Para las pull request se necesitaban 2 revisores que confirmaran que la funcionalidad estaba correctamente implementada.

Para la gestión de cambios o incidencias se creaba una Issue en Github donde se le asignaba la etiqueta fix y se seguía la plantilla creada para este tipo de situaciones para explicar con detenimiento el por qué del surgimiento de esta issue. 

En cuanto a la comunicación del grupo, se han utilizado dos medios de comunicación: Whatsapp y Discord. En Whatsapp normalmente se acordaban las horas para las reuniones grupales y se avisaba de que se habían terminado funcionalidades o preguntar dudas. En Discord se revisaban las pull request, se realizaban documentos y se realizaban las reuniones.

### Descripción del sistema

El equipo decide-full-tortuga-almacenamiento usó como base las [propuestas de mejora](https://github.com/EGCETSII/decide/blob/master/doc/issues.md#almacenamiento-de-votos-cifrados) expuestas en el documento publicado en el repositorio de Decide de la asignatura. A continuación se detallan las distintas funcionalidades realizadas:
#### Panel de administración
Para que los administradores pudieran observar datos acerca del censo, votaciones y votos se ha desarrollado un panel de administración utilizando la tecnología de React. De esta forma, los administradores pueden observar de manera sencilla datos claves de la aplicación, como podría ser el caso de la lista referente al censo, o bien, la lista de votaciones con su respectivo resultado, dicho resultado aparecerá si se ha aplicado la acción de Tally sobre la votación, ambas listas se actualizan en tiempo real con la capacidad de ser filtradas por cada campo. Por otro lado se ha implementado una gráfica de tipo tarta, la cual proporciona información sobre la proporción de votos de la votación seleccionada, dicha selección se realiza mediante un formulario, en el cual se introduce el id de la votación deseada.
#### Migración de la base de datos de la aplicación
Se realizó la tarea de migración de la base de datos de la aplicación a una no relacional, en un principio se intentó realizar dicha migración a una base de datos distribuida, Cassandra. Sin embargo, tras encontrarnos con muchos problemas en dicha migración y debido al escaso tiempo del que disponemos durante el cuatrimestre, finalmente se realizó la migración a MongoDB satisfactoriamente, solucionando antes los problemas encontrados en dicha migración referentes a los tests ya existentes y a la visualización del recuento de votos.

#### Edición de un voto realizado
Para la realización de esta tarea se han mantenido las comprobaciones correspondientes que permiten votar en una encuesta, a continuación se ha realizado una consulta para obtener el voto de la base de datos en caso de haber votado previamente, en caso de existir se elimina dicho voto y se guarda el nuevo voto, y en caso de no existir un voto previo se guardará directamente el voto.

#### Copias de seguridad
Para dar la posibilidad a los usuarios de volver hacia una copia de seguridad existente, se ha hecho uso de los comandos que proporciona MongoDB para ello. Para poder integrar esta funcionalidad al panel de administración realizado con React, se han definido diferentes end-points en la API de decide para de esta forma poder realizar las llamadas correspondientes a los métodos necesarios desde la interfaz de la aplicación. A parte se ha creado una función que permite la automatización de automatización a una hora determinada del sistema que esta controlada por 2 botones para activarla o desactivarla a placer por el usuario.

#### Ventana de aviso de edición de voto (No implementado en main)
Para que el usuario pudiera saber si ya ha votado en una votación, se realizó la implementación de una ventana de aviso que avisaba de que ese usuario ya había votado en esa votación y si quería que su nueva votación era la que el usuario deseaba votar. Esta funcionalidad se implentó mediante la librería Tkinter en un principio, pero debido a incompatibilidades con los otros sistemas de los miembros del grupo que no usaban Linux, realizamos la misma funcionalidad mediante la librería Easygui, a pesar del cambio de librería seguían los problemas de incompatibilidades. Debido a las incompatibilidades, se abortó la implementación de esta funcionalidad aunque, en sistemas Linux funciona sin ningún tipo de problema.

### Visión global del proceso de desarrollo
Como propuesta de cambio proponemos permitir que el usuario pudiera modificar la fecha que se utiliza como base para la generación automática de las copias de seguridad. Para implementar dicha funcionalidad se propone añadir un campo modificable por el usuario que se utilizará como variable para introducir la fecha que el usuario desea generar de manera automática la copia de seguridad.

Una vez que se introduzca la fecha deseada, esta se registrará en una variable que se utilizará para compararse con la variable existente que realiza una función como reloj. Una vez el reloj marque la hora que se ha introducido en la vista de React se realizará una llamada a la API que generará una copia de seguridad en ese instante y se guardará en la base de datos MongoDB.

Para la implementación de esta funcionalidad es necesario disponer del proyecto decide desarrollado por el grupo, las dependencias necesarias de este proyecto, el proyecto adjunto de React, un editor de código y la funcionalidad de Git.

El proceso para empezar a desarrollar esta funcionalidad será crear una issue que describa la funcionalidad que se quiere implementar, utilizando la plantilla automática proporcionada en el proyecto, una vez creada la issue, se asignarán las etiquetas correspondientes a la funcionalidad a desarrollar  junto con la prioridad que esta tendrá. A continuación se asignará el proyecto al que pertenece la funcionalidad junto al entregable al que pertenece y las personas encargadas de desarrollar dicha funcionalidad. Una vez terminado este proceso se creará la rama siguiendo la política de creación de ramas definida por el equipo, se asociará la rama con la issue creada y se creará una pull request aunque no la funcionalidad no esté finalizada, tras realizar estos pasos, se podrá comenzar con el desarrollo de la funcionalidad.

Una vez desarrollada la funcionalidad, se deberá de comunicar al equipo para que este proceda a revisar que la funcionalidad se ha implementado correctamente, una vez que dos integrantes hayan comprobado que todo funciona correctamente, se procederá a aceptar la pull request para que la rama que contiene la nueva funcionalidad se integre con la rama main.
### Entorno de desarrollo
En nuestro equipo de trabajo hemos usado 2 sistemas operativos que comentaremos a continuación:
#### Linux
3 miembros del equipo han usado el Sistema Operativo Linux con versión 20.04, 2 de ellos realizaron una partición de su disco duro reservada para este Sistema Operativo mientras que, el miembro restante instaló este sistema operativo en un disco duro externo. A continuación, describiremos cómo instalar los sistemas y subsistemas correspondientes:
1. Para instalar el sistema basta con utilizar el iso correspondiente de linux e instalarlo. 
2. Para la instalación de decide hay que seguir los pasos de la práctica 1, en este [enlace](https://1984.lsi.us.es/wiki-egc/images/egc/8/8d/01-Decide-Install_2021.pdf)
3. Para instalar la base de datos de MongoDB hay que seguir el siguiente enlace que se encuentra en el README del proyecto: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/.
4. Para la instalación de Node.js se siguió el siguiente enlace: https://nodejs.org/en/download/package-manager/. Para usar el panel de control se accederá a la carpeta dentro del proyecto con nombre decide_panel y se usará el comando npm install para instalar todas las dependecias.

#### WSL
Existe una persona en el grupo que hace uso de la versión WSL 2.0, para hacer uso de esta herramienta se seguirán los siguientes pasos:
1. Para poder instalar Linux en Windows, se deberá habilitar la característica “Subsistema de Windows para Linux”, se deberá escribir en PowerShell con permisos de administrador y ejecutar el código:
`wsl --install`

Con este comando se habilitarán todos los componentes opcionales necesarios, se descargará el kernel de Linux más reciente, se establecerá WSL2 como predeterminado y se instalará una distribución de Linux (Ubuntu) de forma automática.
2. Para la instalación de Decide se debe seguir los pasos de la práctica 1, en este [enlace](https://1984.lsi.us.es/wiki-egc/images/egc/8/8d/01-Decide-Install_2021.pdf)
3. Para la instalación de MongoDB hay que seguir los pasos de este [enlace](https://docs.microsoft.com/es-es/windows/wsl/tutorials/wsl-database).
4. Para la instalación de Node.js hay que seguir los pasos de este [enlace](https://docs.microsoft.com/es-es/windows/dev-environment/javascript/nodejs-on-wsl). Una vez realizados estos pasos se podrá utilizar npm normalmente y podremos instalar las dependencias necesarias con `npm install`.

#### Mac
2 miembros del equipo han usado el Sistema Operativo Mac OS Monterey con versión 21.1 en Macbook Air con el chip M1. A continuación, describiremos cómo instalar los sistemas y subsistemas correspondientes:
1. Para la instalación de decide hay que seguir los pasos de la práctica 1, en este [enlace](https://1984.lsi.us.es/wiki-egc/images/egc/8/8d/01-Decide-Install_2021.pdf), ya que sirven tanto para Linux (Ubuntu) como para Mac.
2. Para instalar la base de datos de MongoDB hay que seguir el siguiente enlace que se encuentra en el README del proyecto: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/.
3. Para la instalación de Node.js se siguió el siguiente enlace: https://apuntes.de/nodejs/instalacion-en-mac/#gsc.tab=0. Para usar el panel de control se accederá a la carpeta dentro del proyecto con nombre decide_panel y se usará el comando npm install para instalar todas las dependecias.

### Ejercicio de propuesta de cambio
Tras finalizar el apartado de Visión global del proceso de desarrollo se realizará lo siguiente:

Ahora se procede a clonar el repositorio del proyecto utilizando el comado:
git clone url del respositorio.

Una vez clonado el repositorio debemos crear el entorno para la instalación de las dependencias del proyecto:

python3 -m venv <nombre del entorno>

Para acceder al entorno se usa el comado:

source <nombre el entorno>/bin/activate

Una vez estamos en el entorno debemos entrar en la carpeta del proyecto clonado, tras entrar debemos y ejecutar el comando para instalar todas las dependencias del proyecto:

pip install -r requeriments.txt

A continuación entramos en la carpeta de decide y configuramos las base de datos utilizando la guia https://docs.mongodb.com/manual/tutorial/
Una vez configurada la base de datos realizamos las migraciones con los comandos:

./manage.py makemigrations y ./manage.py migrate

A continuación se introduce un super usuario con correspondiente a la base de datos:

./manage createsuperuser 

A continuación se arranca el servidor mediante el comando:

./manage.py runserver --settings=decide.test_settings

Cuando el proyecto esté corriendo, paralelamente se deberá acceder a la carpeta decide_panel e instalaremos Node mediante el siguiente comando:

npm install

Una vez instalado se deberá arrancar mediante el siguiente comando:

npm run start:local

Automáticamente se nos abrirá el navegador donde accederemos al panel de control, una vez aquí nos iremos a la vista llamada Backups y veremos que se genera una copia de seguridad a la hora que indiquemos y a su lado aparecerá la hora en tiempo real. Podremos cambiar la hora en la que se generará esta copia de seguridad en el archivo Backups.js situado en la carpeta decide_panel/src/components. Creamos una variable para guardar la hora a la que el usuario desea realizar la copia de seguridad y la función para modificarla, a continuación creamos una función que pasado un parámetro modifique el valor de esta variable definida. Luego creamos un input para que introduzca la hora que desea hacer la copia de seguridad y validamos que la fecha sólo pueda ser introducida en un formato específico para evitar problemas. En el input llama a esta función y, si todo funciona correctamente modifica el valor de la variable y esa variable se introduce en la condición para activar la generación automática de la copia de seguridad si se cumple la condición completa. 

### Conclusiones y trabajo futuro
· En este trabajo hemos aprendido a adaptarnos a un entorno de trabajo nuevo formando un proyecto grupal más amplio subdividido en 4 equipos de 6 personas con un framework nuevo para todos que es Django. Debido a un trabajo grupal con más miembros, hemos aprendido a subdividirnos mejor las tareas y a mejorar la comunicación aunque, este último punto puede mejorarse ya que, en algunas ocasiones han surgido problemas de discrepacias entre miembros de distintos subequipos.

· Algunos aspectos a mejorar a parte de la comunicación se trata de las horas a las que se realizaban las reuniones de nuestro equipo ya que, se realizaban a las 23:00 normalmente y es una hora en la que los miembros puede que no estén del todo operativos y, por último, revisar las pull request con mayor rapidez.

· Las mejoras para cursos siguientes son: implementar botones en la vista de Votings para que las votaciones se empiecen, paren y resuman al clickar sólo una vez en vez de seleccionarlas y luego seleccionar qué opción de las 3 comentadas hacer.
