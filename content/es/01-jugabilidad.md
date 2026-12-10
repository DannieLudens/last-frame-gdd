# Jugabilidad

## Resumen de jugabilidad

### Breve

Un jugador controla a Ollie desde una cámara en picado. En cada uno de los 5 sets, su meta es encontrar la cinta del set y llegar a la puerta de salida sin ser borrada. Los obstáculos son caricaturas de IA que patrullan con visión, oído y "olfato" (siguen el rastro de tinta cuando ella está herida), cámaras de seguridad y reflectores. Las tácticas son esconderse en la oscuridad, moverse agachada, evitar el ruido, distraer y, cuando hace falta, atacar con la pluma de tinta o con el corrector.

### Detallado

Cada set es un laberinto de props a escala gigante. Las caricaturas de IA siguen rutas de patrulla y tienen tres estados: patrulla, investigar (cuando oyen un ruido, ven algo raro o encuentran un rastro de tinta) y persecución (cuando la ven). Si un enemigo golpea a Ollie, ella pierde un corazón de 3 y sangra tinta: durante unos 6 segundos deja un rastro que los enemigos pueden seguir, aunque se esconda. Sin corazones, la borran: puede reintentar el set hasta 2 veces antes del game over.

**Un minuto de juego:** la jugadora espera agachada detrás de una caja mientras un enemigo pasa. Ve la cinta del set al otro lado de una zona iluminada por un reflector. Lanza una gota de tinta contra una lata lejana: el enemigo va a investigar el ruido y después mira hacia el lugar del disparo. Aprovecha para cruzar por la sombra, pero pisa virutas de lápiz; otro enemigo llega y la golpea con su borrador con intención de borrarla. Pierde un corazón y empieza a sangrar tinta, y el enemigo sigue su rastro. Cambia al corrector con Q, rodea unas cajas hasta que el rastro se seca, se acerca por la espalda y lo borra de un golpe. Recoge la cinta y aparece un cuadro de su pasado: ella actuando como vaquera en su viejo show.

La tinta es escasa: se conserva de un set a otro y se recarga con tinteros. Eliminar enemigos es posible, pero pasar sin ser vista suele ser más seguro y más rápido.

## Modos

- **Un jugador (alcance del bootcamp):** campaña de 5 sets: el set 1 es tutorial, los sets 2, 3 y 4 se juegan en orden y el set 5 es el final contra El Reemplazo. Es el modo que se construye y se presenta en el pitch.
- **Multijugador (planeado, fuera del alcance actual):** el equipo revisará cómo incorporarlo cuando las mecánicas base estén listas. La idea es un modo cooperativo: varias caricaturas olvidadas, cada una con su propia cinta e historia, escapan juntas. Nadie quiere ser olvidado.

## Condiciones de victoria y derrota

- **Ganar un set:** recoger la cinta del set y llegar a la puerta de salida. La puerta solo se abre con la cinta del set actual.
- **Ganar el juego:** superar los 5 sets y vencer a El Reemplazo en el set de ideas potenciales para volver al aire.
- **Final de la pelea:** al vencer a El Reemplazo, Ollie recoge la última cinta (la única del set 5) y entra por la bóveda a una sala de cine. Ahí pone sus cintas en el proyector, ve los resultados del set y empieza la cinemática final.
- **Derrota:** perder los 3 corazones. Ollie es borrada, todo se vuelve oscuridad y aparece la pantalla de derrota, donde puede reintentar el set o salir. Tiene 2 reintentos por set; si los gasta o sale, se muestran los resultados y vuelve al menú principal. Al reintentar, empieza el set de nuevo con los 3 corazones y la tinta con la que entró, y busca otra vez la cinta. También pierde si se acaba el tiempo: en los sets 2, 3 y 4 hay 3 minutos antes de que la puerta quede sellada y todo caiga en el olvido. El set 1 y el set 5 no tienen límite. Los tiempos se ajustan después de las pruebas.
- **Resultados:** al salir por la puerta de cada set, el juego se pausa y muestra uno por uno el tiempo, las veces que vieron a Ollie, los enemigos borrados y los corazones perdidos. Después cae un sello con la nota, de S a D, y una frase. Cada vez que la ven suma 2 puntos, y cada enemigo borrado y cada corazón perdido suman 1: 0 puntos es S, hasta 2 es A, hasta 4 es B, hasta 7 es C y más es D. El tiempo se muestra, pero no cuenta. En el set 1 los enemigos borrados no cuentan, porque ahí se aprende a borrarlos, y borrar a El Reemplazo nunca cuenta. Desde el panel se puede continuar o reintentar el set, lo que gasta uno de sus 2 reintentos. Los puntos se ajustan después de las pruebas. Al terminar el set 5 se ve una cinemática corta: con todas sus memorias recuperadas, Ollie es la caricatura más completa del estudio y la sacan al aire en vivo.

## Ciclo principal (core loop)

El ciclo que se repite en cada set:

1. **Observar:** leer patrullas, cámaras, luces y ruido del suelo desde la sombra.
1. **Planear:** elegir ruta, distraer con ruido o con un disparo, o preparar un ataque por la espalda.
1. **Moverse:** avanzar agachada o correr entre zonas oscuras, evitando reflectores y virutas que hacen ruido.
1. **Reaccionar:** si la ven o la golpean, huir, alejar a los enemigos de su rastro, disparar tinta o cambiar al corrector.
1. **Recolectar:** tomar la cinta del set, tinteros (munición) y corazones para recuperar vida.
1. **Avanzar:** cruzar la puerta hacia el siguiente set.

```mermaid
flowchart LR
  A[Observar desde la sombra] --> B[Planear ruta o distracción]
  B --> C[Moverse agachada o correr]
  C --> D{¿La vieron o la golpearon?}
  D -- No --> E[Recoger la cinta, tinta o corazones]
  D -- Sí --> F[Huir, despistar el rastro o atacar]
  F --> E
  E --> G{¿Tiene la cinta y llegó a la puerta?}
  G -- No --> A
  G -- Sí --> H[Siguiente set]
```

## Mecánicas principales

Los valores numéricos son iniciales y se ajustan en las pruebas.

### Movimiento y ruido

#### Detalles

Ollie camina con WASD sin hacer ruido, corre con Shift (rápido pero ruidoso) y se agacha manteniendo Espacio o alternando con C (lento, silencioso y con menos rango de detección). Las virutas de lápiz del suelo hacen ruido al pisarlas. Cada ruido tiene un radio y los enemigos que estén dentro van a investigar el punto de origen. Correr cansa: Ollie puede correr unos 4 segundos seguidos; si se agota, no puede volver a correr hasta recuperar parte de la energía, que se llena en 2,5 segundos sin correr.

#### Implementación

PlayerController con CharacterController y el Input System. Correr emite un evento de ruido de 8 m de radio y las virutas, de 6 m. La detección de ruido usa Senses 3 (configuración a cargo de Sebas, por confirmar) o, si hace falta, un NoiseSystem propio que avisa a los EnemyAI dentro del radio. PlayerMovement lleva la energía para correr (Stamina01): baja en 4 s corriendo y sube en 2,5 s sin correr; al vaciarse, IsTired impide correr hasta llegar al 35 %.

### Luz y oscuridad

#### Detalles

Las zonas oscuras esconden a Ollie; los reflectores la exponen y la hacen visible desde más lejos. Ella no tiene luz propia ni la emite. Las plantas grandes de los sets 3 y 5 también la esconden; agachada dentro de una, las cámaras no la ven.

#### Implementación

Zonas de luz y sombra como volúmenes trigger (LightZone) con un valor de exposición de 0 a 1, que multiplica el alcance de la visión del enemigo. (Senses 3 puede manejar la luz como modificador de detección).

### Corazones y rastro de tinta

#### Detalles

Ollie tiene 3 corazones, visibles en el HUD. Cada golpe de un enemigo le quita uno y la hace sangrar tinta: durante unos 6 segundos deja un rastro de gotas en el suelo que los enemigos pueden seguir. Esconderse no borra el rastro; para perderlos hay que alejarse mientras las gotas se secan o enfrentarlos. Hay corazones repartidos por los sets que devuelven uno. Con 0 corazones, la borran: puede reintentar el set hasta 2 veces antes del game over.

#### Implementación

PlayerHealth (3 corazones) publica OnHeartsChanged. InkTrail deja un punto de rastro cada 0,3 s mientras sangra, y cada punto se borra a los 6 s. Los enemigos pueden seguir los puntos con el olfato de Senses 3 o con un componente TrailFollower que va al punto más reciente que tengan a la vista.

### Enemigos: caricaturas de IA

#### Detalles

Caricaturas impresas a laser en papel, siempre sonrientes (sonrisa falsa). Patrullan, investigan ruidos, siguen rastros de tinta y persiguen a Ollie para golpearla con su borrador. No usan armas de fuego. Como son de papel, una gota de tinta los disuelve: se sacuden, se derriten goteando tinta morada y dejan un charco. El corrector, en cambio, los tapa con dos pasadas de cinta correctora que se despegan en trocitos. Hay mínimo 3 enemigos por set; el número final se ajusta en las pruebas.

#### Implementación

EnemyAI con NavMeshAgent y una máquina de estados: Patrol, Investigate, Chase y Stunned (manchado). Percepción con Senses 3 (visión, oído, olfato). Una gota de tinta los elimina; el corrector, de un golpe sigiloso o de dos si no lo es.

### Armas: pluma de tinta y corrector

#### Detalles

Ollie lleva dos armas y cambia entre ellas con Q. Con la pluma equipada, clic izquierdo lanza una gota de tinta en arco hacia donde apunta el mouse: un impacto disuelve al enemigo. La munición es limitada: caben 3 gotas, se conservan de un set a otro y se recargan con tinteros, que son pocos: 8 en los 5 sets, más 3 en la arena de El Reemplazo que reaparecen a los 15 segundos. El disparo hace ruido: el enemigo mira qué fue golpeado y luego investiga de dónde vino. Una gota en una cámara la ciega de 2 a 3 segundos. La gota vuela estirada, con una estela morada; al acertar salpica, y al fallar deja una mancha en el piso o en la pared que dura unos 8 segundos.

Con el corrector equipado, clic izquierdo da un golpe cuerpo a cuerpo. Por la espalda, agachada y sin ser vista, elimina al enemigo de un golpe. Si el enemigo ya la vio, o si lo ataca de frente o de pie, necesita dos golpes: el primero lo congela un segundo y el segundo lo borra. Los golpes del corrector no hacen ruido. Hay un tiempo de espera entre golpes para que no se abuse del ataque.

#### Implementación

WeaponSwitcher alterna entre InkPen y CorrectorMelee con la acción Q del Input System. InkPen toma el punto del suelo con un raycast desde el mouse, calcula el arco y lanza un InkProjectile con Rigidbody que, al impactar, aplica daño y emite ruido. CorrectorMelee revisa si el ataque viene por la espalda (más de 120° desde el frente del enemigo) y si el enemigo está alerta; si no es un golpe sigiloso, el guardia necesita 2 golpes (m_openHitsToErase) y el primero lo congela 1 s. Caben máximo 3 gotas. InkSplashFx dibuja la salpicadura y las manchas, y EraseFx, cómo se borra el enemigo según el arma.

### Cámaras de seguridad

#### Detalles

Barren el área con un cono. Si detectan a Ollie, suena una alarma que llama al enemigo más cercano. No se destruyen: la tinta las ciega de 2 a 3 segundos, aunque casi siempre conviene esconderse mientras miran a otro lado para no gastar tinta.

#### Implementación

SecurityCamera rota entre dos ángulos y usa visión de Senses 3. Al detectar, publica OnAlarm(posición) y el GameManager envía al enemigo más cercano a investigar.

### Cintas, puertas y orden de los sets

#### Detalles

Cada set tiene una sola cinta, el objeto más valioso del juego. Al recogerla se muestra un cuadro del pasado de Ollie (por ejemplo, actuando como vaquera); si queda tiempo, será una animación corta del recuerdo que se ve en ese momento. El HUD lleva la cuenta de cintas (x/5). La cinta es obligatoria: sin ella, la puerta del set no se abre. La puerta de cada set lleva al siguiente: después del set 1 siguen los sets 2, 3 y 4, en ese orden, y al final está el set 5 con El Reemplazo.

#### Implementación

MemoryTape (deriva de Collectible) lee su imagen, o su animación si existe, de un ScriptableObject MemoryData. El GameManager guarda el orden fijo de los sets; SetDoor llama a LoadNextSet(). El gestor de escenas maneja la entrada y salida de cada set y el regreso al menú principal tras el game over.
