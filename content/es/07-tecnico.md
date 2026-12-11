# Aspectos técnicos

## Pantallas

Flujo de pantallas: menú principal; juego (sets 1 a 5, en orden); pausa con acceso a opciones o regreso al menú; recuerdo al recoger una cinta; derrota al perder los 3 corazones o al acabarse el tiempo, con 2 reintentos por set o regreso al menú principal; resultados con nota de S a D al salir de cada set, para continuar o reintentar; cinemática final y créditos.

```mermaid
flowchart TD
  Z[Splash] --> A[Menú principal]
  A -->|Jugar| B[Prólogo: el último cuadro]
  A --> O[Opciones]
  A --> C[Créditos]
  B --> J[Juego: set actual]
  J -->|P o Esc| P[Pausa]
  P -->|Reanudar| J
  P -->|Opciones| O
  P -->|Salir| A
  J -->|Recoge la cinta| R[Recuerdo]
  R --> J
  J -->|Pierde 3 corazones o se acaba el tiempo| G[Derrota]
  G -->|Reintentar: 2 por set| J
  G -->|Sin reintentos o Salir| A
  J -->|Sale por la puerta| S[Resultados del set: nota S a D]
  S -->|Continuar o Reintentar| J
  S -->|Después del set 5| F[Cinemática final]
  F --> C
```

### Pantalla de título

Escenario con telón de teatro, foco cálido sobre Ollie con su pluma y el logo de Last Frame. Botones con forma de cinta de pergamino: Jugar, Opciones y Créditos (más Salir en escritorio).

### En juego

HUD mínimo:

- corazones (máximo 3);
- tintero con la tinta disponible: un frasco que se vacía y se llena, sin números;
- cintas recuperadas (x/5);
- ojo de sigilo (qué tan visible está);
- energía para correr: un anillo alrededor del ojo, solo cuando no está lleno;
- tiempo restante del set (solo en los sets 2, 3 y 4; rojo y titilando en el último minuto);
- arma equipada (pluma o corrector).

#### Inventario

- No hay pantalla de inventario. Lo recogido se refleja directamente en el HUD.

#### Combate

- Ollie tiene 3 corazones como máximo.
- Cada golpe de un enemigo le quita un corazón y la hace sangrar tinta durante unos 6 segundos. Con 0 corazones es borrada: puede reintentar el set hasta 2 veces; después es game over y vuelve al menú principal.
- El ataque cuerpo a cuerpo (corrector) elimina al enemigo de un golpe si lo ataca por la espalda, agachada y sin ser vista; si no, necesita dos golpes.
- El ataque a distancia (pluma) consume tinta, que es muy limitada (caben 3 gotas). La munición no se reinicia: se conserva de un set a otro.

#### Recogibles

Tres tipos de objeto recogible repartidos por las salas:

- **Tintero:** recarga la tinta disponible.
- **Corazón:** devuelve un corazón.
- **Cinta:** una por set; muestra un recuerdo, suma al contador de cintas y abre la puerta del set.

### Menú de opciones

Volumen de música, volumen de efectos, pantalla completa o ventana y vista de controles. Propuesta: idioma (español o inglés).

### Créditos

- Juan Sebastián Gravini Contreras: project manager, programador y sound designer.
- Daniel Esteban Ardila Alzate: programador y UX.
- Oscar Alberto Pinedo Camacho: game artist.
- Laura Muñoz Perez: UI/UX.
- Además: paquetes de Unity, fuentes (Caprasimo y DynaPuff, licencia OFL), sonidos y música con su licencia, y la declaración del uso de IA.

## Motor

Unity 6. Es el motor del bootcamp y el que el equipo conoce; tiene NavMesh para la IA de los enemigos, el Input System para los controles y exporta a WebGL para publicar en itch.io. Se apoya en paquetes de la Asset Store: Senses 3 (percepción de enemigos), Flat Kit (sombreado toon y contorno tipo caricatura).

## Controles

**Movimiento:** WASD

- Mueve a Ollie en las cuatro direcciones. Caminar no produce ruido.

**Correr:** Shift (mantener)

- Aumenta la velocidad y produce ruido que los enemigos cercanos pueden oír. Al soltarla, vuelve a caminar.

**Agacharse:** Espacio (mantener) o C (alternar). No se usa Ctrl porque en el navegador Ctrl + W cierra la pestaña

- Reduce la velocidad, el ruido y el rango en que los enemigos la detectan.

**Atacar:** Clic izquierdo

- Con la pluma: lanza una gota de tinta en arco hacia donde apunta el mouse. Consume tinta.
- Con el corrector: golpe cuerpo a cuerpo. Por la espalda y sin ser vista, elimina de un golpe; si no, de dos.

**Cambiar arma:** Q

- Alterna entre la pluma de tinta y el corrector.

**Interactuar:** E

- Recoge tinteros, corazones y la cinta.

**Pausa:** P o Esc (en pantalla completa del navegador, Esc solo sale de la pantalla completa)

- Pausa y reanuda la partida. Desde la pausa se puede volver al menú principal.

**Apuntar:** Mouse (posición x y)

- Apunta el disparo de tinta.
