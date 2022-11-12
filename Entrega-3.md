# Entrega 3
## Nuevas Funcionalidades
* Ver estudiantes por profesor
* Recuperación de contraseña
* Buscar profesores por nombre
* Buscar estudiantes por nombre
* Buscar estudiantes por nivel de japonés
* Dar de alta nuevas clases de estudiantes
* Buscar intereses por nombre
* Agregar enlaces externos a las clases

## Funcionalidades Existentes
* Dar de alta nuevos profesores 
* Dar de baja a los profesores
* Modificar profesores
* Dar de alta nuevos intereses de estudiantes
* Dar de baja a los intereses de estudiantes
* Ingreso a Murasaki
* Dar de baja a los estudiantes
* Dar de alta nuevos estudiantes
* Ver detalle de un estudiante

## Modificaciones/Mejoras
* Modificar estudiantes
* Ver detalle de las clases de estudiantes

## Funcionalidades eliminadas
* Ver todos los estudiantes

## Casos de uso
![](https://firebasestorage.googleapis.com/v0/b/ap-portfolio-gv.appspot.com/o/casosDeUso3.jpg?alt=media&token=b5777721-3ac3-45c5-9dea-388eec9217af)
* **[NUEVO] Ver estudiantes por profesor:** Dentro de la aplicación, en la vista de estudiantes, se podra visualizar a todos los estudiantes del profesor de la actual cuenta ingresada.
* **[NUEVO] Recuperación de contraseña:** Si el usuario que quiere ingresar en la aplicación no sabe/recuerda su contraseña, este puede apretar el botón de recuperación de contraseña del login y proveer de su email para su recuperación.
* **[NUEVO] Buscar profesores por nombre:** Se puede filtrar a los profesores por nombre, en la tabla de profesores puede ingresar un nombre que va a ser utilizado para buscar coincidencias entre los nombres de los profesores.
* **[NUEVO] Buscar estudiantes por nombre:** Dentro de la tabla de estudiantes, hay un campo de texto en el cual se puede ingresar un nombre que va a ser utilizado para buscar coincidencias entre los nombres de los estudiantes.
* **[NUEVO] Buscar estudiantes por nivel de japonés:** De la misma manera en que se filtra a los estudiantes por nombre, también se puedrá filtrar a los estudiantes por su nivel de japonés ingresando un numero en dicho campo de texto dentro de la tabla de estudiantes.
* **[NUEVO] Dar de alta nuevas clases de estudiantes:** Dentro de la tabla de estudiantes se puede encontrar un ícono de portapapeles(clipboard) el cual abrirá un modal con los campos necesarios para el registro de una nueva clase del estudiante seleccionado, este, va a mostrar el nombre del estudiante en el título del modal.
* **[NUEVO] Buscar intereses por nombre:** Se puede filtrar por nombre dentro de la tabla de intereses ingresando el nombre ingresado en el campo de texto que será utilizado para buscar coincidencias entre los nombres de los intereses.
* **[NUEVO] Agregar enlaces externos a las clases:** Dentro del modal de registro de clases de los estudiantes, se puede visualizar un botón que habilitara dos campos de texto donde se deberá ingresar el nombre del enlace y el propio enlace que se van a motrar adjuntos a la clase dentro de los detalles de estudiantes.
* **[MODIFICADO/MEJORADO] Modificar estudiantes:** Dentro de la vista de modificación del estudiante, ahora no se podrá seleccionar quien es el profesor que tendrá asignado al estudiante, sino que se autoasigna al profesor que actualmente este usando el sistema.
* **[MODIFICADO/MEJORADO] Ver detalle de las clases de estudiantes:** Dentro de la vista del detalle de los estudiantes se podrá ver una línea temporal con todas las clases que se agregaron al estudiante.
* **Dar de alta nuevos profesores:** Dentro de la aplicación hay un apartado para los profesores con una tabla que contiene un botón (+ Agregar) el cual abrira un modal con los campos necesarios para la creación de un profesor.  
* **Dar de baja a los profesores:** Dentro de la tabla de profesores, por cada profesor, hay disponible un ícono de tacho que abrirá un modal el cual permitira eliminar al profesor seleccionado del sistema.
* **Modificar profesores:** Dentro de la misma tabla de profesores, por profesor, hay disponible un ícono de lápiz que abriá un modal el cual permitira modificar el nombre del profesor, pero no su email.
* **Dar de alta nuevos intereses de estudiantes:** Dentro de la aplicación hay un apartado para los intereses de los estudiantes con una tabla que contiene un botón (+ Agregar) el cual abrira un modal con los campos necesarios para la creación de un interes, este va a poder ser utilizado posteriormente en la creación de estudiantes.
* **Dar de baja a los intereses de estudiantes:** Dentro de la tabla de intereses, por cada interés, hay disponible un ícono de tacho que abrirá un modal el cual permitira eliminar al interés seleccionado del sistema.
* **Ingreso a Murasaki:** Se puede ingresar al sistema por medio de la vista "login" que es la primera que se muestra y por la cual se autenticaran los profesores con un usuario y contraseña.
* **Dar de alta nuevos estudiantes:** Dentro de la aplicación hay un apartado para los estudiantes (principal) con una tabla que contiene un botón (+ Agregar) el cual nos enviará a una vista alternativa que nos proveera de los campos necesarios para la creación del estudiante en el sistema. 
* **Dar de baja a los estudiantes:** Dentro de la tabla de estudiantes, por cada estudiante, hay disponible un ícono de tacho que abrirá un modal el cual permitira eliminar el estudiante seleccionado del sistema.
* **Ver detalle de un estudiante:** Dentro de la tabla de estudiantes, por cada estudiante, hay disponible un ícono de ojo que enviara al usuario a una vista alternativa el cual contendrá todos los detalles de un estudiante, tanto los datos personales, como de contacto, sus intereses.
* **[ELIMINADO] Ver todos los estudiantes:** Los profesores ya no pueden ver todos los estudiantes del sistema.