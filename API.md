# Endpoint

| Recurso | Método | Endpoint | Descripción | Request Body | cuerpo respuesta Error Status Code |
|:---|:---|:---|:---|:---|:---|
| <span style='color: #9C27B0; font-weight: bold;'>AUTENTICACION</span> | <span style='color: #4CAF50; font-weight: bold;'>POST</span> | /usuario/registrar | Se registra un usuario | {"nombre_usuario" : nombre_usuario, "contrasena" : contrasena, "mail" : mail} | (400, {"error" : "datos invalidos"}) (422, {"error":"el mail ingresado ya existe en el sistema"})|
| | | | | |  |
| | <span style='color: #4CAF50; font-weight: bold;'>POST</span> | /club | Crea un club | {"nombre_club" : nombre_club, "avatar" : dir_logo} | (400, {"error" : "datos invalidos"}), (422, {"error":"el usuario ya tiene un club creado"}) |
| | | | | | |
| | <span style='color: #4CAF50; font-weight: bold;'>POST</span> | /usuario/iniciar-sesión | Inicia sesion | {"mail" : mail, "contrasena" : contrasena} | (400, {"error" : "datos invalidos"}),  (422, {"error":"mail o password incorrectos"}) |
| | | | | | |
| | | | | | |
| <span style='color: #9C27B0; font-weight: bold;'>CLUB</span> | <span style='color: #4CAF50; font-weight: bold;'>POST</span> | /club/{club_id}/jugadores | Crea un nuevo jugador en lista de jugadores de un club | {"nombre_jugador":"nombre","pacss": {"power": 0-100,"agility": 0-100,"control": 0-100, "speed": 0-100, "strength": 0-100},"numero":10} | (400, {"error" : "datos invalidos o usuario en partido"}), (422, {"error":"nombre de jugador con skills seleccionadas ya existen en el sistema, skills negativas o suma de puntaje mayor a 300"}) |
| | <span style='color: #2196F3; font-weight: bold;'>GET</span> | /club/{club_id}/jugadores | Obtiene todos los jugadores de un club | | |
| | <span style='color: #2196F3; font-weight: bold;'>GET</span> | /club/{club_id} | Obtiene el nombre y el avatar del club | | (404, {"error":"El club no existe"}) |
| | <span style='color: #F44336; font-weight: bold;'>DELETE</span> | /club/jugadores/{jugador_id} | Borra al jugador de un club | | (400, {"error" : "usuario en partido"}), (404, {"error":"El jugador no existe"}) |
| | | | | |  |
| <span style='color: #9C27B0; font-weight: bold;'>COMPORTAMIENTOS</span> | <span style='color: #4CAF50; font-weight: bold;'>POST</span> | /usuario/comportamientos | Crea un nuevo comportamiento al usuario | {"nombre_comportamiento": nombre_comportamiento, "codigo_python": codigo} | (400, {"error" : "datos invalidos o usuario en partido"}), (422, {"error":"El nombre del comportamiento ya existe"}) |
| | <span style='color: #2196F3; font-weight: bold;'>GET</span> | /usuario/comportamiento | Obtiene una lista con los comportamientos de un usuario | | |
| | <span style='color: #FF9800; font-weight: bold;'>PUT</span> | /usuario/{comportamiento_id} | Modifica un comportamiento | {"codigo_python": codigo} | (400, {"error" : "datos invalidos o usuario en partido"}),  (404, {"error":"El comportamiento no existe"}) |
| | <span style='color: #F44336; font-weight: bold;'>DELETE</span> | /usuario/{comportamiento_id} | Elimina un comportamiento | | (400, {"error" : "usuario en partido"}), (404,{"error":"El comportamiento no existe"}) |
| | | | | |  |
| <span style='color: #9C27B0; font-weight: bold;'>PARTIDOS</span> | <span style='color: #FF9800; font-weight: bold;'>PUT</span> | /partidos/{partido_id}/asignar_comportamiento | Asigna un comportamiento al jugador con el id seleccionado | { "jugador" : jugador_en_partido_id , "comportamiento" : comportamiento_id } | (400, {"error" : "datos invalidos"}), (404, {"error":"El comportamiento o el jugador en partido no existen"}) |
| | <span style='color: #FF9800; font-weight: bold;'>PUT</span> | /partidos/{partido_id}/cambio | Setea la flag del cambio en los jugadores | { "titular" : jugador_en_partido_id , "suplente" : jugador_en_partido_id } | (400, {"error" : "datos invalidos"}), (404, {"error":"Alguno de los jugadores en partido no existen"}) |
| | <span style='color: #FF9800; font-weight: bold;'>PUT</span> | /partidos/{partido_id}/iniciar | Inicia un partido | | |
| | | | | | |
| <span style='color: #9C27B0; font-weight: bold;'>LIGAS</span> | <span style='color: #4CAF50; font-weight: bold;'>POST</span> | /ligas | Crea una nueva liga | {"nombre_liga" : nombre_liga,"duracion_partido": duracion, "min_equipos": min,"max_equipos": max,"privada": bool, "contrasena":"opcional"} | (400, {"error" : "datos invalidos"}),  (422, {"error":"El nombre de la liga ya existe"}) |
| | <span style='color: #F44336; font-weight: bold;'>DELETE</span> | /ligas/{liga_id} | Elimina una liga | | (404, {"error":"La liga a eliminar no existe"}) |
| | <span style='color: #2196F3; font-weight: bold;'>GET</span> | /ligas | Devuelve la lista de todas las ligas | | |
| | <span style='color: #FF9800; font-weight: bold;'>PUT</span> | /ligas/{liga_id}/{club_id} | Une un club a una liga | {"titulares": [{"jugador_id": x, "comportamiento_id": 10},  {"jugador_id": y, "comportamiento_id": 11}, {"jugador_id": z, "comportamiento_id": 10}],"suplentes": [{"jugador_id": x'}, {"jugador_id": y'}, {"jugador_id": z}]} 
| | <span style='color: #FF9800; font-weight: bold;'>PUT</span> | /ligas/{liga_id}/iniciar | Inicia una Liga | | (404, {"error":"La liga no existe"}) |
| | <span style='color: #4CAF50; font-weight: bold;'>POST</span> | /ligas/{liga_id}/fixture | Crea todos los partidos que le correspondan a una liga | | (404, {"error":"La liga no existe"}) |
| | <span style='color: #2196F3; font-weight: bold;'>GET</span> | /ligas/{liga_id}/ranking | Obtiene el ranking de la liga | | (404, {"error":"La liga no existe"}) |
| | <span style='color: #2196F3; font-weight: bold;'>GET</span> | /ligas/{liga_id}/fixture | Obtiene el fixture de la liga | | (404, {"error":"La liga no existe"}) |
| | | | | | |
| <span style='color: #9C27B0; font-weight: bold;'>PARTIDO AMISTOSO</span> | <span style='color: #4CAF50; font-weight: bold;'>POST</span> | /amistoso/invitar | Crea un partido entre el club del usuario y un club nulo | {"id_invitado" : club_id} | (400, {"error" : "datos invalidos"}) |

# Websocket

| Canal | Evento | Propósito | Mensaje |
| :--- | :--- | :--- | :--- |
| **`ws/partidos/{partido_id}`** | inicio_partido | Mostrar los datos de los equipos al iniciar el partido. | `{"evento": "inicio_partido","club_izquierda": {"club_id":,"nombre": ,"titulares": [{"id": ,"dorsal": ,"nombre": }],"suplentes": [{"id": ,"dorsal": ,"nombre": }]},"club_derecha": {"club_id": ,"nombre": ,"titulares": [{"id": ,"dorsal": ,"nombre": }],"suplentes": [{"id": ,"dorsal": ,"nombre": }]}}` |
| | Tick | Mostrar el partido en curso en el tick actual. Timer, posicion de la pelota y datos de los jugadores. | `{"evento": "tick", "Jugadores": [{"id": ,"dorsal": , "posicion": [x, y]}], "pelota": [x,y]}` |
| | Asignacion comportamiento | Actualizar el comportamiento del jugador. Tambien se manda en tick 0. | `{"Jugador": jugador_id, "Comportamiento": nombre_comportamiento}` |
| | Gol | Actualizar el marcador de goles | `{"evento": "gol","id_club": ,"nombre_club":}` |
| | Entretiempo | Pausa el juego y efectua los cambios. | `{"event": "entretiempo", "cambios": [{"sale": jugador_en_partido_id, "entra": jugador_en_partido_id}]*}` |
| | partido_finalizado | Informa del final del partido y el ganador (O empate) | `{"evento": "partido_finalizado","resultado": ,"ganador": None si hay empate,"goles_club_izquierda": ,"goles_club_derecha":}` |
| **`ws/liga/{liga_id}`** | Un club se unió | Actualizar la lista de clubes de la liga | `{"event": "union", "nuevo_club_id": club_id, nuevo_club_nombre: nombre_club, "avatar": dir_logo}` |
| | Un club abandonó | Actualizar la lista de clubes de la liga | `{"event": "abandono", "club_eliminado" : club_id}` |
| | Liga iniciada | Crear fixture, iniciar partidos que correspondan | `{"event": "liga_iniciada"}` |
| | Liga finalizada | Muestra el ranking de la liga a cada usuario, borra la liga y redirecciona los usuarios al menu | `{"event": "liga_finalizada"}` |
| | Partido finalizado | Actualizar ranking de la liga | `{"event": "ranking_refresh"}` |
| **`ws/{usuario_id}`** | Se crea una liga | Actualizar la lista de las ligas | `{"event":"nueva_liga", "liga_id": liga_id, "nombre_liga": liga_nombre, "minimo_jugadores": min_clubes, "maximo_clubes": max_clubes, "es_privada": bool}` |
| | Se inicia una liga | Actualizar lista de ligas | `{"event":"liga_iniciada", "liga_id": liga_id}` |
| | Finaliza una liga | Actualizar la lista de las ligas y el Ranking global | `{"event": "liga_finalizada", "liga_id" : liga_id}` |
| | Se crea un club | Actualizar la lista de clubes | `'evento': 'nuevo_club','datos': {'id':,'nombre_club': ,'avatar': }` |
| | Invitacion a partido amistoso | Mostrar invitacion al club que fue invitado | `"evento": "amistoso.invitacion_creada","amistoso": {"amistoso_id": amistoso.id,"tipo":,"estado":,"club_creador_id":,"club_invitado_id":}` |
| | Amistoso aceptado | Notificar la aceptacion de una invitacion | `"evento": "amistoso.aceptado","amistoso": {"amistoso_id":,"tipo":,"estado":,"club_creador_id":,"club_invitado_id":}` |
| | Rechazo de amistoso | Actualizar la lista de amistosos en espera | `"evento": "amistoso.rechazado","amistoso": {"amistoso_id": ,"estado":,"club_creador_id":,"club_invitado_id":}` |

# Primitivas

```python
"""
Primitivas que podrá utilizar el usuario al crear comportamientos. Ademas de las primitivas, se conocerán las posiciones de los arcos, y se podrá acceder a los pacss del jugador de la forma jugador.power, jugador.ability, jugador.control, jugador.speed, jugador.strength.
"""

def obtener_posicion_pelota() -> (int, int):
    """Devuelve la posición (x,y) de la pelota.

    Return:
        Tupla con posición (x,y) de la pelota.

    """

def obtener_posicion_compañeros() -> ((int, int), (int, int)):
    """Devuelve una tupla con la posición (x,y) de los compañeros.

    Return:
        Tupla de tuplas con posición (x,y) de los compañeros.

    """
def obtener_mi_posicion() -> (int, int):
    """Devuelve una tupla con la posición (x,y) del jugador con el comportamiento asignado.

    Return:
        Tupla con la posición (x,y) del jugador con el comportamiento asignado..

    """

def obtener_posicion_contrincantes() -> [(int, int), (int, int), (int, int)]:
    """Devuelve una lista con las posiciónes (x,y) de los contrincantes.

    Return:
        Lista de tuplas con posición (x,y) de los contrincantes.

    """


def caminar_hacia(direccion):
    """Hace que el jugador camine hacia una dirección.

    Args:
        direccion: pueden ser {adelante, atrás, arriba, abajo}.

    """

def patear_pelota(fuerza, direccion):
    """Hace que el jugador patee la pelota hacia una dirección si está dentro de su control.

    Args:
        fuerza: porcentaje de la fuerza del jugador que se quiera usar.
        direccion: pueden ser {adelante, atrás, arriba, abajo}.

    """
```