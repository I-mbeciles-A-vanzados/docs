# Alcance

Este documento define el alcance del sistema, es decir, los límites, funcionalidades y exclusiones del sistema a desarrollar. Su propósito es establecer de manera clara qué se implementará y qué no, con el fin de alinear las expectativas del cliente y servir como referencia para el desarrollador y la valoración del producto final.
El objetivo es implementar el sistema de un juego llamado "FútBot" que consiste en una simulación de partidos de fútbol con clubes y ligas donde los jugadores serán manejados por bots y los usuarios podrán controlarlos usando comportamientos (correr, patear, etc). Cada partido será un enfrentamiento entre dos usuarios (clubes) que deberán estar activos.

## El sistema del juego constará de las siguientes características y funcionalidades:

* **Sistema de Registro e Inicio de Sesión**:
  * El sistema permitirá el acceso únicamente a jugadores registrados, por lo que existirá persistencia de los datos de los usuarios. Para registrarse, el jugador tendrá que ingresar un nombre de usuario, una contraseña, un email, el nombre de su club y seleccionar un logo para el mismo. 
  * Para el inicio de sesión el usuario deberá ingresar el email con el que se registró y su contraseña.

* **Jugadores**:
  * Se implementará un apartado para que el usuario pueda crear jugadores. La creación de un jugador implica que se ingrese el nombre del jugador, PACSS (Power, Agility, Control, Speed, Strength) y el dorsal de la camiseta. Cada skills tendrá una puntuación de 0 a 100. La suma de todos los skills deberá ser de 300 puntos.
  * El usuario podrá eliminar jugadores.

* **Comportamientos**:
  * Se implementará un apartado para que el usuario pueda crear comportamientos. Cada comportamiento consta de un nombre y un código en Python. 
  * Se proporcionarán comportamientos primitivos que el usuario podrá utilizar. 
  * El usuario podrá eliminar o modificar comportamientos.

* **Funcionalidad de los partidos**:
  * Los partidos comienzan con los jugadores titulares que cada usuario haya seleccionado. Dentro de un partido el usuario podrá ver sus jugadores seleccionados con sus correspondientes comportamientos y PACSS, y a los 6 jugadores del rival.
  * El usuario podrá cambiar el comportamiento de sus jugadores, las veces que quiera, y además pedir un cambio de jugadores en cualquier momento del partido. El cambio de jugadores se realizará en el entretiempo y el jugador suplente toma el comportamiento del titular al que reemplaza. Se podrá realizar 1 cambio por cada entretiempo, los cuales no se acumularán. Cada partido tendrá 3 entretiempos.

* **Gestión de Liga**:
  * Se implementará un apartado donde el usuario podrá crear una liga online. Para su creación deberá ingresar: cantidad máxima y mínima de equipos (mínimo 3 equipos), nombre de la liga, contraseña (opcional)  y duración de los partidos.
  * Al unirse a una liga se deberá seleccionar 3 jugadores suplentes, 3 jugadores titulares, a los cuales se les debe asignar un comportamiento. El creador de una liga se une a la misma obligatoriamente, y es el único que puede iniciarla. Otros clubes pueden unirse a una liga no iniciada.
  * Al iniciarse la liga se proporcionará un fixture con los partidos que se jugarán. Los usuarios podrán ver en vivo los partidos que se estén jugando y una tabla de posiciones.
  * Los usuarios podrán unirse a más de una liga a la vez.

* **Sistema de ranking de Liga**:
  * En cada liga se proporcionará un tabla la cual estará sujeto a los puntos de los clubes pertenecientes a la liga.
  * Se podrá ver: Nombre de club, puntos en la liga, goles a favor, goles en contra y diferencia de goles. Los datos en este ranking se basan solo en partidos jugados en la liga correspondiente.

* **Sistema de ranking global**:
  * Se proporcionará un ranking global que contendrá a todos los clubes del juego junto con sus correspondientes puntos, goles a favor, goles en contra y diferencia de goles.
  * Los puntos se sumarán al club mediante victorias de ligas PÚBLICAS.

* **Partidos amistosos (públicos/privados)**:
  * Los usuarios podrán jugar partidos amistosos contra otros usuarios a través de una invitación. Los jugadores deberán seleccionarse antes de iniciar el partido (6 jugadores, 3 titulares y 3 suplentes).
  * Los partidos amistosos PRIVADOS no sumarán puntos para el ranking global.

## El sistema quedará exento de las siguientes funcionalidades:

* No se hará un mantenimiento, ni actualizaciones del sistema luego de su finalización.
* No se hará un sistema para que los jugadores se comuniquen vía chat o chat de voz.
* Los jugadores no podrán abandonar un partido ni una liga ya iniciada.
* No se implementará un sistema de arbitraje.
* No se podrá modificar las skills (PACCS) de los jugadores.
* No se podrá ver partidos amistosos de otros clubes.
* No habrá ningún apartado para ver los partidos ya jugados.
* Una vez registrado un usuario no podrá ser eliminado.