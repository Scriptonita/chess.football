# Chess.Football — Reglas del juego

> Juego de estrategia por turnos para dos jugadores que combina el movimiento de las piezas de ajedrez con el objetivo del fútbol: marcar más goles que el rival lanzando el balón contra su rey.

---

## 1. Visión general

- **Jugadores**: 2 (blancas y negras).
- **Objetivo**: marcar más goles que el rival. Se marca un gol cuando un pase alcanza la casilla del rey contrario.
- **Turnos**: alternos. En cada turno se dispone de un número de **Puntos de Acción (PA)** configurable al crear la partida (entre **1 y 5**; por defecto, 5).

---

## 2. El tablero

El tablero es rectangular: **9 columnas (A–I) × 12 filas (1–12)**, en total 108 casillas.

<img src="../assets/gameboard.png" alt="Tablero de Chess.Football" width="400">

### Las áreas

Cada equipo tiene un **área de 5×2 casillas** en su lado del campo:

- **Área blanca**: columnas C–G, filas 1–2.
- **Área negra**: columnas C–G, filas 11–12.

Reglas sobre las áreas:

1. El **rey solo puede moverse dentro de su propia área**. Nunca puede salir, ni siquiera llevando el balón.
2. Las **demás piezas del mismo equipo no pueden entrar en su propia área**.
3. Las piezas rivales **sí pueden entrar** libremente en el área contraria.
4. El **rey es intocable**: ninguna pieza rival puede pisar su casilla. Solo el balón (mediante un pase) puede alcanzarla.

---

## 3. Las piezas

Cada equipo dispone de **8 piezas** con movimientos inspirados en el ajedrez:

| Pieza        | Cantidad | Posición inicial (blancas) | Rol                        |
|--------------|----------|----------------------------|----------------------------|
| Rey (K)      | 1        | E2                         | Portería / objetivo        |
| Dama (Q)     | 1        | E6                         | Mediocampista              |
| Torre (R)    | 2        | A2, I2                     | Defensas laterales         |
| Alfil (B)    | 2        | D3, G5                     | Defensas centrales         |
| Caballo (N)  | 2        | C5, F3                     | Delanteros                 |

Las piezas negras se sitúan en una posición espejo en su lado del campo.

### Movimientos

| Pieza   | Movimiento                                          | ¿Salta piezas? | Restricción de área           |
|---------|-----------------------------------------------------|----------------|-------------------------------|
| Rey     | 1 casilla en cualquier dirección                    | No             | **Solo dentro de su área**    |
| Dama    | Casillas ilimitadas en cualquier dirección          | No             | No puede entrar en su área    |
| Torre   | Casillas ilimitadas en horizontal o vertical        | No             | No puede entrar en su área    |
| Alfil   | Casillas ilimitadas en diagonal                     | No             | No puede entrar en su área    |
| Caballo | En forma de L (2+1)                                 | **Sí**         | No puede entrar en su área    |

Reglas adicionales:

- **Bloqueo**: todas las piezas excepto el caballo se ven bloqueadas por otras piezas en su camino. El caballo salta por encima de cualquier pieza.
- **No puedes moverte a una casilla ocupada por una pieza propia.**
- **Puedes moverte a la casilla de una pieza rival únicamente si esa pieza lleva el balón** (entrada o *tackle*) — **salvo el rey rival, que es intocable**.

---

## 4. Estructura del turno

Cada turno, el jugador activo recibe los **Puntos de Acción (PA)** definidos al crear la partida — un valor configurable entre **1 y 5** (5 por defecto). Cada acción cuesta 1 PA.

### Saque inicial

Quién hace el saque del primer turno depende del modo de juego:

- **Partida online (PvP)**: sacan siempre las **blancas**.
- **Entrenamiento (vs bot)**: saca el bando **elegido por el jugador** al crear la partida.

En ambos casos el saque lo realiza la **dama** del bando que saca, que empieza con el balón en su casilla central. Los saques **tras un gol** se rigen por la regla de la [sección 7](#7-después-de-un-gol) (saca el equipo que ha encajado).

### Acciones disponibles

1. **Mover** — desplazar una pieza propia a una casilla válida.
   - Cada pieza solo puede moverse **una vez por turno**.
   - Si la pieza lleva el balón, este se desplaza con ella (*conducción*).

2. **Pasar** — la pieza que tiene el balón lo lanza a una casilla destino.
   - La pieza no se mueve, solo viaja el balón.
   - El balón vuela siguiendo el patrón direccional de la pieza.
   - Cada pieza solo puede pasar **una vez por turno**. Un pase al rey rival (el disparo a puerta, ver la [sección 6](#6-cómo-marcar-un-gol)) también cuenta como su pase.
   - Las **piezas propias** del recorrido **no afectan al pase**: el balón vuela por encima de ellas.
   - Una **pieza rival** en el trayecto **intercepta el pase** (o es **gol** si esa pieza rival es el rey). Los pases del **caballo** son la excepción: saltan por encima de todo, solo importa la casilla de destino.

3. **Terminar turno** — finalizar el turno voluntariamente cediendo los PA restantes.

### Cuándo termina el turno

- Al llegar a 0 PA.
- Cuando el jugador termina el turno voluntariamente.
- Al producirse una **intercepción** o un **gol** (final forzado).

### Restricciones

- Una pieza que ya se ha movido en este turno no puede volver a moverse.
- Cada pieza dispone como máximo de **un movimiento y un pase por turno**, independientes entre sí: puede moverse y pasar en el mismo turno (2 PA en total), en cualquier orden.
- Una pieza que ya ha pasado en este turno no puede volver a pasar, aunque recupere el balón. Recuperar la posesión (recepción, entrada o balón suelto) no devuelve ni el movimiento ni el pase ya usados.
- Una pieza que acaba de ganar el balón y todavía no ha pasado en este turno sí puede pasar, incluido el disparo al rey rival.
- Los permisos de todas las piezas se renuevan al empezar cada turno, también en el primer turno tras un gol.
- Puedes mover varias piezas distintas en el mismo turno.
- Solo puedes hacer un pase si una de tus piezas tiene el balón.

---

## 5. El balón

El balón siempre está en una casilla del tablero. Puede estar **suelto** o **en posesión** de una pieza.

### Cómo ganar la posesión

- **Captura en el camino**: si una pieza lineal (rey, dama, torre o alfil) se mueve y el balón está en su recorrido, lo recoge automáticamente.
- **Captura en el destino**: cualquier pieza (incluido el caballo) que termine su movimiento en la casilla del balón suelto, lo recoge.
- **Entrada (*tackle*)**: al moverte a la casilla de una pieza rival que lleva el balón, le robas la posesión y la pieza rival es desplazada a una casilla ortogonal adyacente libre.
  - **No se puede entrar al rey rival.**
  - El desplazamiento sigue una **prioridad fija**: derecha → izquierda → arriba → abajo. La pieza rival ocupa la primera casilla ortogonal libre en ese orden. Las direcciones son las del tablero, iguales para los dos equipos: arriba es hacia la fila 12.
  - La casilla que el atacante **acaba de vacar** cuenta como libre para el desplazamiento: si las otras 3 ortogonales están ocupadas pero el atacante venía de una de ellas, el rival cae allí.
  - Las casillas del **área propia** de la pieza desplazada **nunca cuentan como libres**, ni siquiera la que el atacante acaba de vacar: ahí solo puede estar su rey.
  - Si tras aplicar lo anterior **no queda ninguna casilla libre** para el desplazado, la entrada **no está permitida** (el movimiento es ilegal).

### Conducción

Cuando una pieza con el balón se mueve, el balón viaja con ella. El coste es 1 PA, igual que un movimiento normal. El rey puede conducir el balón, pero **sigue sin poder salir de su área**.

### Pasar

- La pieza con balón lo lanza a una casilla válida sin moverse.
- Los destinos del pase siguen el mismo patrón direccional que el movimiento de la pieza. Las piezas del recorrido **no eliminan casillas de la lista de destinos** (puedes apuntar a cualquier casilla del rayo direccional), pero si una pieza rival se encuentra en el trayecto **interceptará el pase** — o, si esa pieza rival es el rey, será **gol**. Ver [Intercepción](#intercepción) y [Cómo marcar un gol](#6-cómo-marcar-un-gol).
- Coste: 1 PA.

### Intercepción

Cuando una pieza **no caballo** realiza un pase, el balón viaja en línea recta. Si una pieza rival (que no sea su rey) se encuentra en ese camino:

- La pieza rival **más cercana al pasador** intercepta el balón.
- El turno del jugador que pasó **termina inmediatamente** (los PA se ponen a 0).

> **Importante**: los pases del caballo **no pueden ser interceptados**. El balón "salta" hasta el destino exacto.

### Fuera de juego

Una pieza que **no sea el rey** no puede **terminar el turno con el balón dentro del área rival**.

- Si el turno termina así (por agotar los PA, por terminarlo voluntariamente o por cualquier otro motivo), esa pieza queda en **fuera de juego** y el balón pasa al **rey rival**, en su casilla.
- No hay turno de aviso: basta con terminar un turno así.
- Que el rey rival reciba el balón cuenta como **toque de una pieza rival** a efectos de la cesión al portero (9b): levanta el bloqueo del portero del equipo que ha cometido el fuera de juego.

**Motivo**: evita que un equipo aparque el balón dentro del área rival, donde solo el rey puede defender.

---

## 6. Cómo marcar un gol

Se marca gol cuando un **pase** alcanza la casilla del rey rival:

- **Pases lineales** (dama, torre, alfil, rey): el balón viaja por el camino. La primera pieza rival que se encuentra:
  - Si es el **rey rival** → **¡GOL!** (el balón se detiene en la casilla del rey y el turno termina).
  - Si es **otra pieza rival** → intercepción.
- **Pases de caballo**: solo importa la casilla exacta de destino. Si el destino es el rey rival → **¡GOL!**

> Truco táctico: un pase dirigido **más allá del rey** en línea recta también es gol — el balón se detiene en el rey al ser la primera pieza rival del camino.

---

## 7. Después de un gol

1. El marcador se actualiza (+1 para el equipo que marcó).
2. El tablero se reinicia a la formación inicial.
3. El equipo **que ha encajado** saca: su dama empieza con el balón en el centro.
4. El equipo que ha encajado juega el primer turno tras el gol.

---

## 8. Final del partido

El partido termina cuando un equipo alcanza el **número de goles objetivo** definido al crear la partida.

- El objetivo de goles es **configurable entre 1 y 10** (por defecto, 3).
- En cuanto un bando llega a ese número, el partido finaliza inmediatamente y ese bando es declarado vencedor.
- **No existen empates**: dado que el objetivo de goles siempre exige un goleador, siempre hay un ganador.

---

## 9. Reglas especiales del rey

### 9a. El rey no puede retener el balón más de un turno

El rey puede recibir el balón y conservarlo durante ese turno, pero **debe soltarlo antes de que termine su siguiente turno**.

- Si el rey termina el turno con el balón, queda marcada la condición *el rey debe soltar*.
- En el **siguiente turno** de ese equipo, el rey está obligado a pasar el balón.
- Si el jugador no ha pasado con el rey al llegar al último PA, el sistema **suelta el balón automáticamente** a una casilla **adyacente libre** del rey (consumiendo ese último PA). Se prueban primero las 4 casillas ortogonales y, si todas están ocupadas, las 4 diagonales.
- El indicador del último PA activo se transforma en una corona (👑) avisando al jugador.

**Motivo**: evita que un jugador que va ganando aparque el balón con su rey para alargar el tiempo.

### 9b. Cesión al portero

Una vez que el rey suelta el balón (de forma voluntaria o automática), **ninguna pieza del mismo equipo puede devolverle el balón al rey** hasta que una pieza rival lo toque.

- Cuando el rey pasa, queda bloqueado como receptor.
- La casilla del rey queda excluida de los destinos válidos de pase para sus compañeros.
- El bloqueo se levanta cuando una **pieza rival toca el balón** (mediante intercepción, entrada o gol).

**Motivo**: refleja la regla de cesión al portero en el fútbol — evita que el equipo pase repetidamente al rey para perder tiempo.

---

## 10. Glosario rápido

- **PA (Puntos de Acción)**: configurable entre 1 y 5 al crear la partida (5 por defecto); cada acción cuesta 1 PA.
- **Conducir**: mover una pieza llevando el balón.
- **Pasar**: lanzar el balón sin mover la pieza.
- **Entrada / Tackle**: moverte a la casilla de un rival con balón para robárselo.
- **Intercepción**: pieza rival que captura un pase en su recorrido; el turno del pasador termina.
- **Gol**: pase que alcanza la casilla del rey rival.
- **Área**: zona de 5×2 casillas en cada extremo del campo; dentro de la propia área solo puede estar el rey (las piezas rivales sí pueden entrar).
- **Fuera de juego**: terminar el turno con una pieza que no es el rey en posesión del balón dentro del área rival; el balón pasa al rey rival.

---
