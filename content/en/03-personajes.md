# Characters

Character sheets. The traits come from the story and the art sketches; whatever is still open is marked.

## Ollie

- **Name:** Ollie.
- **Role:** playable protagonist.
- **Origin:** star of a 1980s cartoon who did everything in her show (adventurer, cowgirl, detective). After it was cancelled, she was left forgotten in the studio.
- **Personality:** brave, rebellious, clever and a bit nostalgic. She is at war with oblivion and with the decision to replace her with perfect but soulless animations.
- **Look:** classic cartoon with pencil lines, rounded shapes and a silhouette that reads well from above. Rebel-girl outfit: slate blue jacket (#687589), muted brick pants (#A65F45) and boots. Brown hair.
- **Abilities:** walk, run, crouch, ink pen (ranged), correction fluid (melee), weapon swap with Q. Health: 3 hearts.
- **Animations:** idle, walk, run, crouch, shoot ink, correction fluid hit, swap weapon, get hit and bleed ink, get erased, pick up tape, victory.

How Ollie evolved: the team voted between three sketches and two palettes, and chose sketch 3 with palette B.

```galeria
assets/img/personajes/protagonista-v1-boceto.png | v1: chosen sketch (number 3 of 3)
assets/img/personajes/protagonista-v2-color.png | Final version: sketch 3 with palette B
```

```galeria
assets/img/personajes/protagonista-bocetos.png | The three sketches that were voted on
assets/img/personajes/protagonista-opciones-color.png | The six sketch and palette combinations (B and C)
```

## AI cartoons (enemies)

- **Role:** regular enemies. Number per set: at least 3, to be tuned during testing.
- **Concept:** generic characters like the ones seen today in ads made with AI. The current reference shows them in office and business clothes (progress and productivity), but the final design is still open.
- **Personality:** permanent smile, efficient, emotionless.
- **Look:** perfect lines, symmetry, bright saturated colors, as if printed on paper. The opposite of Ollie's pencil lines.
- **Behavior:** they patrol, investigate noises, follow the ink trail and chase with their eraser. One ink drop or one correction fluid hit takes them out; from behind and unseen, the correction fluid does it silently.
- **Animations:** patrol, investigate, chase, hit with eraser, get stained, dissolve.

```galeria
assets/img/personajes/enemigos-referencia.png | Current enemy reference
```

> [!ia] This enemy reference was made with AI (ChatGPT). The final design is still open.

## The Replacement (final boss)

- **Role:** boss of set 5.
- **Concept:** a copy of Ollie perfected with AI, but soulless, made to replace her for good. Oscar is drawing the sketch.
- **Look:** the same design as hers, but perfect, vector-like and shiny, with no hand-drawn lines.
- **Behavior:** patrols, listens, smells and chases like the AI cartoons, but while it is awake, ink and correction fluid do not hurt him.
- **Projectors:** set 5 has 4 film projectors. Ollie presses E on one to project one of her memories; The Replacement walks up to the screen and stays hypnotized for 4 seconds. Only then do ink or correction fluid take 1 health, and the hit wakes it up. Each projector can be used once.
- **Health and phases:** 4 health, one per projector. Rehearsal (4): chases at 3.5 m/s and strikes every 1.2 s. Copy (3): 3.9 m/s, strikes every 1.05 s and calls 1 guard. Double (2): 4.3 m/s, every 0.9 s and calls 2 guards. Final cut (1): 4.7 m/s, every 0.8 s and calls 3 guards. Ollie runs at 6 m/s. Values will be tuned during testing.
- **Health bar:** at the top of the screen, with its name and the current phase.
- **When defeated:** it dissolves and drops the last tape; the remaining cartoons dissolve and the cameras shut down.

```galeria
assets/img/personajes/reemplazo-referencia-ia.png | The Replacement: Ollie "perfected" by AI
```

> [!ia] This image was generated with AI from Ollie's design. That is exactly why it works as a reference for The Replacement: it is the perfect, soulless version. Oscar is drawing the final sketch.
