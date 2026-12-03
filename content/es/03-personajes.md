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
- **Concepto:** personajes genéricos como los que hoy se ven en anuncios hechos con IA. La referencia actual los muestra con ropa de oficina y de empresarios (progreso y productividad), pero el diseño final está por definir.
- **Personalidad:** sonrisa permanente, eficientes, sin emoción.
- **Aspecto:** líneas perfectas, simetría, colores brillantes y saturados, como impresos en papel. Todo lo contrario al trazo de Ollie.
- **Comportamiento:** patrullan, investigan ruidos, siguen el rastro de tinta y persiguen con su borrador. Una gota de tinta o un golpe de corrector los elimina; por la espalda y sin ser vista, el corrector lo hace en silencio.
- **Animaciones:** patrullar, investigar, perseguir, golpear con borrador, mancharse, disolverse.

```galeria
assets/img/personajes/enemigos-referencia.png | Referencia actual de los enemigos
```

> [!ia] Esta referencia de los enemigos se hizo con IA (ChatGPT). El diseño final está por definir.

## El Reemplazo (jefe final)

- **Rol:** jefe del set 5.
- **Concepto:** una copia de Ollie perfeccionada con IA, pero sin alma, hecha para sustituirla del todo. Oscar hace el boceto.
- **Aspecto:** el mismo diseño de ella, pero perfecto, vectorial y brillante, sin trazo a mano.
- **Comportamiento:** patrulla, oye, huele y persigue como las caricaturas de IA, pero mientras está despierto la tinta y el corrector no le hacen daño.
- **Proyectores:** en el set 5 hay 4 proyectores de cine. Ollie pulsa E en uno para proyectar uno de sus recuerdos; El Reemplazo camina hasta la pantalla y queda hipnotizado 4 segundos. Solo entonces la tinta o el corrector le quitan 1 de vida, y el golpe lo despierta. Cada proyector se usa una vez.
- **Vida y fases:** 4 de vida, una por proyector. Ensayo (4): persigue a 3,5 m/s y golpea cada 1,2 s. Copia (3): 3,9 m/s, golpea cada 1,05 s y llama a 1 guardia. Doble (2): 4,3 m/s, cada 0,9 s y llama a 2 guardias. Corte final (1): 4,7 m/s, cada 0,8 s y llama a 3 guardias. Ollie corriendo va a 6 m/s. Los valores se ajustan en las pruebas.
- **Barra de vida:** arriba de la pantalla, con su nombre y la fase actual.
- **Al vencerlo:** se disuelve y suelta la última cinta; las caricaturas que quedan se disuelven y las cámaras se apagan.

```galeria
assets/img/personajes/reemplazo-referencia-ia.png | El Reemplazo: Ollie "perfeccionada" por IA
```

> [!ia] Esta imagen se generó con IA a partir del diseño de Ollie. Sirve como referencia de El Reemplazo justamente por eso: es la versión perfecta y sin alma. Oscar hace el boceto final.
