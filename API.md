# Endpoint

| Recurso | Método | Endpoint | Descripción | Request Body | cuerpo respuesta Error Status Code | 
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CLUB** | GET | `/club/{club_id}/jugadores` | Obtiene todos los jugadores de un club | | |
| | GET | `/club/{club_id}` | Obtiene el nombre y el avatar del club | | (404, {"error":"El club no existe"}) |
| | DELETE | `/club/jugadores/{jugador_id}` | Borra al jugador de un club | | (400, {"error" : "usuario en partido"})<br>(404, {"error":"El jugador no existe"}) |
| **COMPORTAMIENTOS** | POST | `/usuario/comportamientos` | Crea un nuevo comportamiento al usuario | `{"nombre_comportamiento": nombre_comportamiento, "codigo_python": codigo}` | (400, {"error" : "datos invalidos o usuario en partido"})<br>(422, {"error":"El nombre del comportamiento ya existe"}) |
| | GET | `/usuario/comportamiento` | Obtiene una lista con los comportamientos de un usuario | | |
| | PUT | `/usuario/{comportamiento_id}` | Modifica un comportamiento | `{"codigo_python": codigo}` | (400, {"error" : "datos invalidos o usuario en partido"})<br>(404, {"error":"El comportamiento no existe"}) |
| | DELETE | `/usuario/{comportamiento_id}` | Elimina un comportamiento | | (400, {"error" : "usuario en partido"})<br>(404, {"error":"El comportamiento no existe"}) |
| **PARTIDOS** | GET | `/partidos/{partido_id}/espectador` | Espectar un partido en vivo | | |
| | PUT | `/partidos/{partido_id}/asignar_comportamiento` | Asigna un comportamiento al jugador con el id seleccionado | `{ "jugador" : jugador_en_partido_id , "comportamiento" : comportamiento_id }` | (400, {"error" : "datos invalidos"})<br>(404, {"error":"El comportamiento o el jugador en partido no existen"}) |
| | PUT | `/partidos/{partido_id}/cambio` | Setea la flag del cambio en los jugadores | `{ "titular" : jugador_en_partido_id , "suplente" : jugador_en_partido_id }` | (400, {"error" : "datos invalidos"})<br>(404, {"error":"Alguno de los jugadores en partido no existen"}) |
| | PUT | `/partidos/{partido_id}/iniciar` | Inicia un partido | | |
| **LIGAS** | POST | `/ligas` | Crea una nueva liga | `{"nombre_liga" : nombre_liga, "duracion_partido": duracion, "min_equipos": min, "max_equipos": max, "privada": bool, "contrasena":"opcional"}` | (400, {"error" : "datos invalidos"})<br>(422, {"error":"El nombre de la liga ya existe"}) |
| | DELETE | `/ligas/{liga_id}` | Elimina una liga | | (404, {"error":"La liga a eliminar no existe"}) |
| | GET | `/ligas` | Devuelve la lista de todas las ligas | | |
| | PUT | `/ligas/{liga_id}/{club_id}` | Une un club a una liga | `{"titulares": [{"jugador_id": x, "comportamiento_id": 10}, {"jugador_id": y, "comportamiento_id": 11}, {"jugador_id": z, "comportamiento_id": 10}]` | (404, {"error":"La liga a unirse no existe"}) |
| | PUT | `/ligas/{liga_id}/iniciar` | Inicia una Liga | | (404, {"error":"La liga no existe"}) |
| | POST | `/ligas/{liga_id}/fixture` | Crea todos los partidos que le correspondan a una liga | | (404, {"error":"La liga no existe"}) |
| | GET | `/ligas/{liga_id}/ranking` | Obtiene el ranking de la liga | | (404, {"error":"La liga no existe"}) |
| | GET | `/ligas/{liga_id}/fixture` | Obtiene el fixture de la liga | | (404, {"error":"La liga no existe"}) |
| **PARTIDO AMISTOSO** | POST | `/amistoso/invitar` | Crea un partido entre el club del usuario y un club nulo | `{"id_invitado" : club_id}` | (400, {"error" : "datos invalidos"})<br>(404, {"error":"El club invitado no esta registrado en el sistema"}) |
| | PUT | `/amistoso/{club_id}/{partido_id}/unirse` | Una un club a un partido ya creado | `{"titulares": {"titular1":{"id":jugador_id, "comportamiento":comportamiento_id}, "titular2":{"id":jugador_id, "comportamiento":comportamiento_id}}, "titular3":{"id":jugador_id, "comportamiento":comportamiento_id}}, "suplentes":[lista de ids]}` | (404, {"error":"jugadores o comportamientos seleccionados no existen"}) |
| | DELETE | `/amistoso/{partido_id}/rechazar` | Elimina el partido | | (404, {"error" : "el partido a eliminar no existe"}) |
| **RANKING** | GET | `/ranking` | Devuelve la lista ordenada de todos los clubes con sus correspondientes estadisticas | | |

# Websockets

| Canal | Evento | Propósito | Mensaje |
| :--- | :--- | :--- | :--- |
| **`ws/partidos/{partido_id}`** | Tick | Mostrar el partido en curso en el tick actual. Timer, posiciones de la pelota y jugadores, comportamientos. | `{"event": "tick", "Jugadores": [{"id": jugador_en_partido_id, "posicion": (x,y)}]*, "pelota" : (x,y)}` |
| | Asignacion comportamiento | Actualizar el comportamiento del jugador. Tambien se manda en tick 0. | `{"Jugador": jugador_id, "Comportamiento": nombre_comportamiento}` |
| | Gol | Actualizar el marcador de goles | `{"event": "gol", "anotador": club_id}` |
| | Entretiempo | Pausa el juego y efectua los cambios. | `{"event": "entretiempo", "cambios": [{"sale": jugador_en_partido_id, "entra": jugador_en_partido_id}]*}` |
| | Finalizar | Finaliza el juego | `{"event": "finalizar", "ganador": "nombre_club", "logo_ganador": dir_logo, "goles_ganador": goles, "goles_perdedor": goles}` |
| **`ws/liga/{liga_id}`** | Un club se unió | Actualizar la lista de clubes de la liga | `{"event": "union", "nuevo_club_id": club_id, nuevo_club_nombre: nombre_club, "avatar": dir_logo}` |
| | Un club abandonó | Actualizar la lista de clubes de la liga | `{"event": "abandono", "club_eliminado" : club_id}` |
| | Liga iniciada | Crear fixture, iniciar partidos que correspondan | `{"event": "liga_iniciada"}` |
| | Liga finalizada | Muestra el ranking de la liga a cada usuario, borra la liga y redirecciona los usuarios al menu | `{"event": "liga_finalizada"}` |
| | Partido finalizado | Actualizar ranking de la liga | `{"event": "ranking_refresh"}` |
| **`ws/{usuario_id}`** | Se crea una liga | Actualizar la lista de las ligas | `{"event":"nueva_liga", "liga_id": liga_id, "nombre_liga": liga_nombre, "minimo_jugadores": min_clubes, "maximo_clubes": max_clubes, "es_privada": bool}` |
| | Se inicia una liga | Actualizar lista de ligas | `{"event":"liga_iniciada", "liga_id": liga_id}` |
| | Finaliza una liga | Actualizar la lista de las ligas y el Ranking global | `{"event": "liga_finalizada", "liga_id" : liga_id}` |
| | Se crea un club | Actualizar la lista de clubes (ranking global) | `{"event": "nuevo_club", "id_club": club_id, "nombre_club": nombre_club, "avatar": /avatar.jpg}` |
| | Invitacion a partido amistoso | Mostrar invitacion al club que fue invitado | `{"event": "invitacion", "partido_id": partido_id, "nombre_retador": nombre_club}` |
| | Rechazo de partido amistoso | Notificar al usuario que su invitacion fue rechazada | `{"event": "rechazado", "nombre_del_invitado": nombre_club}` |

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