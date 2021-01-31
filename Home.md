### ** APLICACION GESTIÓN DE HOSPITAL **
La presente aplicación ha sido desarrollada para el módulo Desarrollo de Interfaces de 2ºDAM.
En dicha aplicación se gestionan 3 tipos de objetos relacionados entre si.
Médicos, Pacientes, Centros de Salud.
En esta wiki se describe un pequeño manual de uso de la aplicación y sus principales funcionalidades.
***

1.  Al iniciarse la aplicación aparece una imagen de carga con una barra de progreso.<br>
 &nbsp;&nbsp;&nbsp;&nbsp; <img src="https://github.com/rmolid/imagenesProyecto/blob/master/carga.png" width="200">
2. Posteriormente se inicia la aplicación donde podemos observar que en la ventana principal hay tres pestañas. <br>
 &nbsp;&nbsp;&nbsp;&nbsp; * Médicos: Donde se podrán gestionar los médicos de los centros de salud. <br>
 &nbsp;&nbsp;&nbsp;&nbsp; * Pacientes : Aquí se podrán gestionar los pacientes de los centros asignándoles un centro de salud con un médico. <br>
 &nbsp;&nbsp;&nbsp;&nbsp; * Centros: Esta pestaña se centra en dar de alta centros de salud en el sistema así como modificarlos o eliminarlos. <br>
 <br> <b> PESTAÑA MÉDICOS:  <b> <br>
En la pestaña de médicos se podrán dar de alta Médicos, siempre y cuando todos los campos estén rellenos y la edad sea mayor que cero. <br>
Es obligatorio que para que un médico pueda ser dado de alta, tenga un centro médico asignado, por lo cual en caso de que no exista ningún centro, 
el usuario deberá de crear primero un centro de salud. <br>
A la hora de eliminar , siempre y cuando un médico tenga algún paciente, esté no podrá ser eliminado, por lo cual se deberán de cambiar a los pacientes con otro médico. <br>

 &nbsp;&nbsp;&nbsp;&nbsp; <img src="https://github.com/rmolid/imagenesProyecto/blob/master/medicos.png" width="500"> 

 <br> <b> PESTAÑA PACIENTES:  <b> <br>
En la pestaña de pacientes se podrán dar de alta pacientes, siempre y cuando todos los campos estén rellenos y el peso sea mayor que cero. <br>
Es obligatorio que para que un paciente pueda ser dado de alta, que tenga un centro de salud asignado y un médico perteneciente a ese centro. <br>

 &nbsp;&nbsp;&nbsp;&nbsp; <img src="https://github.com/rmolid/imagenesProyecto/blob/master/pacientes.png" width="500"> 

 <br> <b> PESTAÑA CENTROS:  <b> <br>
En la pestaña de centros se podrán dar de alta centros de salud, siempre y cuando todos los campos estén rellenos, y la capacidad sea mayor que cero,
el único campo que no es obligatorio es la foto. A la hora de eliminar un centro este no se eliminará mientras tenga médicos asignados o pacientes. <br>

 &nbsp;&nbsp;&nbsp;&nbsp; <img src="https://github.com/rmolid/imagenesProyecto/blob/master/centros.png" width="500"> 
***

