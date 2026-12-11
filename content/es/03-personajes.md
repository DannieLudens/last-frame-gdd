# Personajes

Fichas de los personajes. Los rasgos salen de la historia y de los bocetos de arte; lo que sigue abierto queda marcado.

## Ollie

- **Nombre:** Ollie.
- **Rol:** protagonista jugable.
- **Origen:** estrella de una caricatura de los años 80 que hacía de todo en su show (aventurera, vaquera, detective). Tras la cancelación quedó olvidada en el estudio.
- **Personalidad:** valiente, rebelde, ingeniosa y un poco nostálgica. Está en guerra con el olvido y con la decisión de reemplazarla por animaciones perfectas pero sin alma.
- **Aspecto:** cartoon clásico con trazo a lápiz, formas redondeadas y silueta clara desde arriba. Ropa de chica rebelde: chaqueta azul pizarra (#687589), pantalón ladrillo apagado (#A65F45) y botas. Cabello castaño.
- **Habilidades:** caminar, correr, agacharse, pluma de tinta (distancia), corrector líquido (cuerpo a cuerpo), cambio de arma con Q. Salud: 3 corazones.
- **Animaciones:** idle, caminar, correr, agachada, disparar tinta, golpe con corrector, cambiar arma, recibir golpe y sangrar tinta, ser borrada, recoger cinta, victoria.

Así evolucionó Ollie: el equipo votó entre tres bocetos y dos paletas, y eligió el boceto 3 con la paleta B.

```galeria
assets/img/personajes/protagonista-v1-boceto.png | v1: boceto elegido (el 3 de 3)
assets/img/personajes/protagonista-v2-color.png | Versión final: el boceto 3 con la paleta B
```

```galeria
assets/img/personajes/protagonista-bocetos.png | Los tres bocetos que se votaron
assets/img/personajes/protagonista-opciones-color.png | Las seis combinaciones de boceto y paleta (B y C)
```

## Caricaturas de IA (enemigos)

- **Rol:** enemigos comunes. Cantidad por set: mínimo 3, por ajustar en las pruebas.
- **Concepto:** caricaturas genéricas como las que hoy se ven en anuncios hechos con IA. En el juego son los personajes 38, 68 y 70 del paquete 100 Fantasy Characters, de Blackthornprod. La primera referencia, hecha con IA, los mostraba con ropa de oficina y de empresarios (progreso y productividad).
- **Personalidad:** sonrisa permanente, eficientes, sin emoción.
- **Aspecto:** líneas perfectas, simetría, colores brillantes y saturados, como impresos en papel. Todo lo contrario al trazo de Ollie.
- **Comportamiento:** patrullan, investigan ruidos, siguen el rastro de tinta y persiguen con su borrador. Una gota de tinta los elimina. El corrector los borra de un golpe por la espalda, agachada y sin ser vista; si no, necesita dos golpes.
- **Animaciones:** patrullar, investigar, perseguir, golpear con borrador, mancharse, disolverse.

```vitrina
assets/img/personajes/enemigos-finales.png | Enemigos finales en el juego (100 Fantasy Characters: #38, #68 y #70)
```

```galeria
assets/img/personajes/enemigos-referencia.png | Primera referencia conceptual de los enemigos (IA)
```

> [!ia] Esta primera referencia de los enemigos se hizo con IA (ChatGPT). En el juego, los guardias son del paquete 100 Fantasy Characters, de Blackthornprod.

## El Reemplazo (jefe final)

- **Rol:** jefe del set 5, en la pelea "Mancha la copia".
- **Concepto:** una copia de Ollie hecha con IA a partir de sus dibujos y de sus recuerdos: perfecta, pero sin alma, hecha para sustituirla del todo. No es una IA: la hicieron con IA, con arte perfecto basado en el arte de otros. Diseño y animación: Oscar.
- **Aspecto:** el mismo diseño de ella, pero perfecto, vectorial y brillante, sin trazo a mano.
- **Comportamiento:** para llegar a ella hay que pisar los 5 botones del piso del set 5, que abren la reja del archivo. Cuando Ollie entra, la reja se cierra, se apagan las luces y los recuerdos 1 a 3 salen de las pantallas: con ellos se dibuja El Reemplazo.
- **Regla:** la tinta la mancha y la ciega 3 segundos. Ciega, mareada o golpeada por la espalda sin que vea a Ollie, cualquier golpe de tinta o de corrector le quita una vida. Si persigue a Ollie y la tiene de frente, bloquea la tinta, salvo justo después de atacar.
- **Vida y actos:** 3 vidas, una por cada recuerdo que robó; con cada golpe, un recuerdo sale de ella y vuelve a su proyector. Acto 1, te busca: a oscuras, se porta como un guardia, pero ve más lejos y es más rápida; el primer golpe lo deshace con Ctrl+Z, y después salta cada 6 segundos y lanza la lanza de lejos. Acto 2, se copia: aparecen 4 copias falsas junto a la real; cualquier golpe revienta una falsa, y si no se le pega a la real a tiempo, se vuelve a copiar. Acto 3, se rompe: embiste, y si choca contra una pared queda mareada 3 segundos. Al empezar cada acto, una tarjeta dice qué hacer, y los diálogos esperan a que se pulse una tecla. Los valores se ajustan en las pruebas.
- **Barra de vida:** arriba de la pantalla, dividida en 3 partes, una por vida.
- **Final:** sin recuerdos, cae de rodillas. Ollie pulsa E en el proyector 4 y le muestra su último cuadro, el único recuerdo que nunca salió al aire y que por eso no pudo copiar. El Reemplazo cae y se deshace en píxeles y se abre la bóveda.

```vitrina-doble
assets/img/personajes/reemplazo-final.png | El Reemplazo: diseño y rig final en el juego con su lanza (Oscar)
assets/img/personajes/reemplazo-referencia-ia.png | Referencia conceptual inicial: Ollie "perfeccionada" por IA
```

> [!ia] Esta imagen se generó con IA a partir del diseño de Ollie. Sirve como referencia de El Reemplazo justamente por eso: es la versión perfecta y sin alma. Diseño y animación finales: Oscar.
