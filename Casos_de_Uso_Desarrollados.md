# Casos de uso

Los siguientes casos de usos describen todas las interacciones posibles entre los jugadores y el sistema. Su objetivo es definir el comportamiento esperado del sistema, abarcando tanto las acciones básicas como las situaciones específicas del juego "FútBot".

---

<!-- Caso de Uso 1 -->

<pre>
<b>Caso de uso 1:</b> Registrarse
<b>Actor Primario:</b> Usuario
<b>Escenario Exitoso Principal:</b>
1. El usuario ingresa: nombre de usuario, contraseña, email, nombre de club y avatar.
2. El sistema verifica los datos ingresados y los guarda en el registro de usuarios.
   El sistema redirecciona al usuario a la interfaz de su sesión.

<b>Escenarios Excepcionales:</b>
2.a. El email del usuario ya está en el registro de usuarios del sistema:
     El sistema le notifica al usuario que el email ya está en uso.
2.b. El email no es válido:
     El sistema le notifica al usuario que el email no es válido.
2.c. La contraseña incluye caracteres distintos a letras y/o números:
     El sistema le notifica al usuario que solo debe usar letras o números.
</pre>

<!-- Caso de Uso 2 -->

<pre>
<b>Caso de uso 2:</b> Iniciar sesión
<b>Actor Primario:</b> Usuario
<b>Escenario Exitoso Principal:</b>
1. El usuario ingresa: email y contraseña.
2. El sistema verifica que los datos sean correctos, y redirige al usuario a su sesión principal.

<b>Escenarios Excepcionales:</b>
2.a. Alguno de los datos es incorrecto:
     El sistema le notifica que algún dato es incorrecto.
</pre>

<!-- Caso de Uso 3 -->

<pre>
<b>Caso de uso 3:</b> Crear jugador
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema
<b>Escenario Exitoso Principal:</b>
1. El usuario <u>lista los jugadores del club</u> y clickea la opción <b>Crear jugador</b>.
2. El sistema le muestra la interfaz donde debe ingresar <b>Nombre de jugador</b>, <b>PACSS</b> y <b>Número de camiseta</b>
3. El usuario ingresa los datos y clickea la opción <b>Crear</b>.
4. El sistema crea al jugador y actualiza la lista de jugadores del club.
   El sistema le notifica al usuario que el jugador se creó exitosamente.

<b>Escenarios Excepcionales:</b>
4.a. La suma de los puntajes de las skills supera el límite de 300 puntos:
     El sistema le notifica esto al usuario.
4.b. El valor de una skill no está en el rango 0/100:
     El sistema le notifica esto al usuario.
</pre>

<!-- Caso de Uso 4 -->

<pre>
<b>Caso de uso 4:</b> Listar jugadores
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema
<b>Escenario Exitoso Principal:</b>
1. El usuario clickea el apartado de <b>Jugadores</b>.
2. El sistema muestra la lista con los jugadores del club y la opción <b>Crear jugador</b>.
</pre>

<!-- Caso de Uso 5 -->

<pre>
<b>Caso de uso 5:</b> Eliminar jugador
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema y tiene al menos un jugador creado
<b>Escenario Exitoso Principal:</b>
1. El usuario <u>lista los jugadores del club</u> y selecciona el jugador que quiere eliminar.
2. El sistema le muestra la opción <b>Eliminar jugador</b>.
3. El usuario clickea en <b>Eliminar jugador</b>.
4. El sistema muestra un cartel de verificación.
5. El usuario confirma la eliminación.
6. El sistema elimina el jugador.
</pre>

<!-- Caso de Uso 6 -->

<pre>
<b>Caso de uso 6:</b> Crear comportamiento
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema
<b>Escenario Exitoso Principal:</b>
1. El usuario <u>lista sus comportamientos</u> y clickea la opción <b>Crear comportamiento</b>.
2. El sistema le muestra la interfaz donde debe ingresar <b>Nombre de comportamiento</b> y <b>Código</b>. Además de un listado de <b>Comportamientos primitivos</b>
3. El usuario ingresa la información y clickea la opción <b>Aceptar</b>.
4. El sistema crea el comportamiento y lo muestra en la lista de comportamientos.

<b>Escenarios Excepcionales:</b>
4.a. El código escrito por el usuario no cumple con el formato esperado:
     El sistema le notifica esto al usuario.
</pre>

<!-- Caso de Uso 7 -->

<pre>
<b>Caso de uso 7:</b> Listar comportamientos
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema
<b>Escenario Exitoso Principal:</b>
1. El usuario clickea el apartado de <b>Comportamientos</b>.
2. El sistema muestra la lista con los comportamientos existentes y la opción <b>Crear comportamiento</b>.
</pre>

<!-- Caso de Uso 8 -->

<pre>
<b>Caso de uso 8:</b> Modificar comportamiento
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema y tiene al menos un comportamiento creado
<b>Escenario Exitoso Principal:</b>
1. El usuario <u>lista sus comportamientos</u> y selecciona el comportamiento que quiere modificar.
2. El sistema le muestra las opciones <b>Modificar comportamiento</b> y <b>Eliminar comportamiento</b>.
3. El usuario clickea la opción <b>Modificar comportamiento</b>.
4. El sistema le muestra una interfaz donde podrá modificar el nombre del comportamiento y su código; y un listado de <b>Comportamientos primitivos</b>
5. El usuario ingresa sus modificaciones.
6. El sistema le informa que el comportamiento fue exitosamente modificado.
   El sistema actualiza el comportamiento con las modificaciones.

<b>Escenarios Excepcionales:</b>
6.a. El código escrito por el usuario no cumple con el formato esperado:
     El sistema le notifica la situación al usuario.
</pre>

<!-- Caso de Uso 9 -->

<pre>
<b>Caso de uso 9:</b> Eliminar comportamiento
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema y tiene al menos un comportamiento.
<b>Escenario Exitoso Principal:</b>
1. El usuario <u>lista sus comportamientos</u> y selecciona el comportamiento que quiere eliminar.
2. El sistema le muestra la opción <b>Eliminar comportamiento</b>.
3. El usuario clickea esta opción.
4. El sistema muestra un cartel de verificación con las opciones <b>Si</b> y <b>No</b>.
5. El usuario clickea en <b>Sí</b>.
6. El sistema elimina el comportamiento.
</pre>

<!-- Caso de Uso 10 -->

<pre>
<b>Caso de uso 10:</b> Seleccionar jugadores
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario tiene al menos 1 comportamiento y su club tiene al menos 6 jugadores.
<b>Escenario Exitoso Principal:</b>
1. El usuario confirma la creación/unión de la liga o la invitación del amistoso. 
2. El sistema le muestra una interfaz con los jugadores del club y le solicita que seleccione 3 titulares.
3. El usuario selecciona los jugadores.
4. El sistema le muestra un apartado, por cada jugador, para asignarles un comportamiento.
5. El usuario selecciona los comportamientos.
6. El sistema le muestra una interfaz con los jugadores disponibles del club y le solicita que seleccione 3 suplentes.
7. El usuario selecciona los jugadores.
8. El sistema le muestra un apartado, por cada jugador, para asignarles un comportamiento.
9. El usuario selecciona los comportamientos.
10. El sistema guarda esta configuración como equipo del club hasta que finalice el partido/liga.
</pre>

<!-- Caso de Uso 11 -->

<pre>
<b>Caso de uso 11:</b> Crear liga
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema, tiene al menos 1 comportamiento, y su club tiene al menos 6 jugadores.
<b>Escenario Exitoso Principal:</b>
1. El usuario clickea el apartado de <b>Crear liga</b>.
2. El sistema le muestra la interfaz donde debe ingresar <b>Nombre de liga</b>, <b>Mínimo de clubes</b>, <b>Máximo de clubes</b>, <b>Duración de partidos</b>, y <b>Contraseña</b> (opcional).
3. El usuario ingresa los datos.
4. El sistema le solicita al usuario que seleccione sus jugadores.
5. El usuario <u>selecciona sus jugadores</u>.
6. El sistema lo direcciona a la interfaz de la liga creada.

<b>Escenarios Excepcionales:</b>
4.a El valor ingresado en <b>Mínimo de clubes</b> es menor que 3:
    El sistema le notifica al usuario.
4.b El valor ingresado en <b>Máximo de clubes</b> es menor que <b>Mínimo de clubes</b>:
    El sistema le notifica al usuario.
</pre>

<!-- Caso de Uso 12 -->

<pre>
<b>Caso de uso 12:</b> Iniciar liga
<b>Actor Primario:</b> Creador de la liga
<b>Precondición:</b> El usuario debe tener una liga creada que cumpla por lo menos con la cantidad mínima requerida de clubes unidos.
<b>Escenario Exitoso Principal:</b>
1. El usuario inicia la liga.
2. El sistema genera el fixture con los partidos a jugar, y crea todos los partidos que se jugarán durante la liga</pre>

<!-- Caso de Uso 13 -->

<pre>
<b>Caso de uso 13:</b> Unirse a liga pública
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema, tiene al menos 1 comportamiento, y su club tiene al menos 6 jugadores.
<b>Escenario Exitoso Principal:</b>
1. El usuario selecciona una liga pública a la que se quiere unir.
2. El sistema le muestra la opción <b>Unirse a liga</b>
3. El usuario clickea esta opción.
4. El sistema le solicita al usuario que seleccione sus jugadores.
5. El usuario <u>selecciona sus jugadores</u>.
6. El sistema guarda la configuración del equipo, y une al club del usuario a la liga correspondiente.
   El sistema redirecciona al usuario a la interfaz de la liga correspondiente.
</pre>

<!-- Caso de Uso 14 -->

<pre>
<b>Caso de uso 14:</b> Unirse a liga privada
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El usuario está logueado en el sistema, tiene al menos 1 comportamiento, y su club tiene al menos 6 jugadores.
<b>Escenario Exitoso Principal:</b>
1. El usuario selecciona una liga privada a la que se quiere unir.
2. El sistema le solicita que ingrese una contraseña.
3. El usuario ingresa la contraseña.
4. El sistema verifica que la contraseña ingresada sea correcta.
   El sistema le solicita al usuario que seleccione sus jugadores.
5. El usuario <u>selecciona sus jugadores</u>.
6. El sistema guarda la configuración del equipo, y une al club del usuario a la liga correspondiente.
   El sistema redirecciona al usuario a la interfaz de la liga correspondiente.

<b>Escenarios Excepcionales:</b>
4. La contraseña ingresada es incorrecta:
    El sistema le notifica esto al usuario y le solicita que la ingrese nuevamente.
</pre>

<!-- Caso de Uso 15 -->

<pre>
<b>Caso de uso 15:</b> Abandonar liga
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El club del usuario pertenece a una liga.
<b>Escenario Exitoso Principal:</b>
1. El usuario clickea la opción <b>Abandonar liga</b>
2. El sistema le muestra un mensaje de confirmación. Y en caso de que el usuario sea el creador de la liga, el sistema le advierte que eliminará la liga.
3. El usuario confirma que abandonara la liga.
4. a) Si el usuario no es el creador de la liga: el sistema elimina su club de la liga, y lo redirecciona a la interfaz de su sesión.
   b) Si el usuario es el creador de la liga: el sistema elimina la liga expulsando a todos los clubes que pertenecen a ella, y lo redirecciona a la interfaz de su sesión.
</pre>

<!-- Caso de Uso 16 -->

<pre>
<b>Caso de uso 16:</b> Invitar a jugar amistoso
<b>Actor Primario:</b> Usuario que invita
<b>Precondición:</b> El usuario está logueado en el sistema, tiene al menos 1 comportamiento, y su club tiene al menos 6 jugadores.
<b>Escenario Exitoso Principal:</b>
1. El usuario selecciona un club de la lista de clubes al que quiera invitar.
2. El sistema le muestra la opción <b>Invitar amistoso</b>
3. El usuario clickea esta opción.
4. El sistema le solicita al usuario que seleccione sus jugadores.
5. El usuario <u>selecciona sus jugadores</u>.
6. El sistema guarda la configuración de equipo del usuario y le muestra un modal de “esperando una respuesta” y un timer que cuenta el tiempo restante para que el otro club acepte la invitación.
   El sistema crea un partido entre el club del usuario y un club nulo.


<b>Escenarios Excepcionales:</b>
2. El usuario al que se quiere invitar no tiene al menos 1 comportamiento, y/o su club no tiene al menos 6 jugadores:
    El sistema le notifica al usuario que el club al que quiere invitar no cumple con los requisitos.
</pre>

<!-- Caso de Uso 17 -->

<pre>
<b>Caso de uso 17:</b> Aceptar invitación de partido amistoso
<b>Actor Primario:</b> Usuario invitado
<b>Precondición:</b> Los usuario están logueado en el sistema, tienen al menos 1 comportamiento, y sus clubes tienen al menos 6 jugadores.
<b>Escenario Exitoso Principal:</b>
1. El usuario acepta la invitación a jugar partido amistoso.
2. El sistema le solicita al usuario que seleccione sus jugadores.
3. El usuario <u>selecciona sus jugadores</u>.
4. El sistema une al club del usuario al partido correspondiente y lo inicia.
</pre>

<!-- Caso de Uso 18 -->

<pre>
<b>Caso de uso 18:</b> Rechazar invitación de partido amistoso
<b>Actor Primario:</b> Usuario invitado
<b>Precondición:</b> Los usuario está logueado en el sistema, tiene al menos 1 comportamiento, y su club tienen al menos 6 jugadores.
<b>Escenario Exitoso Principal:</b>
1. a) El usuario rechaza la invitación a jugar partido amistoso.
   b) El usuario no acepta la invitación a jugar partido amistoso.
2. El sistema cierra la invitación y notifica al usuario que lo invitó.
   El sistema borra el partido.
</pre>

<!-- Caso de Uso 19 -->

<pre>
<b>Caso de uso 19:</b> Cambiar el comportamiento de un jugador durante el partido.
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El club del usuario pertenece a un partido iniciado.
<b>Escenario Exitoso Principal:</b>
1. El usuario clickea el apartado del comportamiento actual del jugador al que se lo quiera modificar.
2. El sistema lista los comportamientos existentes del usuario.
3. El usuario selecciona un comportamiento.
4. El sistema actualiza esta modificación en el estado del partido.
</pre>

<!-- Caso de Uso 20 -->

<pre>
<b>Caso de uso 20:</b> Pedir un cambio de jugador.
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El club del usuario pertenece a un partido iniciado.
<b>Escenario Exitoso Principal:</b>
1. El usuario selecciona un jugador titular y un jugador suplente.
2. El sistema le muestra la opción de <b>Cambio de jugador</b>.
3. El usuario clickea esta opción.
4. El sistema actualiza esta información en el estado del partido.
</pre>

<!-- Caso de Uso 21 -->

<pre>
<b>Caso de uso 21:</b> Espectar un partido de la liga
<b>Actor Primario:</b> Usuario
<b>Precondición:</b> El club del usuario pertenece a liga que quiere espectar.
<b>Escenario Exitoso Principal:</b>
1. El usuario selecciona el partido de la liga a la que su club pertenece.
2. El sistema le muestra la opción de <b>Ver partido</b>.
3. El usuario clickea esta opción.
4. El sistema une como espectador al club del usuario.

<b>Escenarios Excepcionales:</b>
4. El club del usuario está jugando en el partido que quiere ver:
   El sistema le notifica esto al usuario y le solicita que la ingrese nuevamente.
</pre>