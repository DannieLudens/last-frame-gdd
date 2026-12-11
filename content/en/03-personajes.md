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
- **Concept:** generic cartoons like the ones seen today in ads made with AI. In the game they are characters 38, 68 and 70 from the 100 Fantasy Characters pack by Blackthornprod. The first reference, made with AI, showed them in office and business clothes (progress and productivity).
- **Personality:** permanent smile, efficient, emotionless.
- **Look:** perfect lines, symmetry, bright saturated colors, as if printed on paper. The opposite of Ollie's pencil lines.
- **Behavior:** they patrol, investigate noises, follow the ink trail and chase with their eraser. One ink drop takes them out. The correction fluid erases them with one hit from behind, crouched and unseen; otherwise it takes two hits.
- **Animations:** patrol, investigate, chase, hit with eraser, get stained, dissolve.

```vitrina
assets/img/personajes/enemigos-finales.png | Final in-game enemies (100 Fantasy Characters: #38, #68 and #70)
```

```galeria
assets/img/personajes/enemigos-referencia.png | Initial enemy concept reference (AI)
```

> [!ia] This first enemy reference was made with AI (ChatGPT). In the game, the guards come from the 100 Fantasy Characters pack by Blackthornprod.

## The Replacement (final boss)

- **Role:** boss of set 5, in the fight "Mancha la copia" (Stain the copy).
- **Concept:** a copy of Ollie made with AI from her drawings and her memories: perfect, but soulless, made to replace her for good. She isn't an AI: she was made with AI, with perfect art based on other people's art. Design and animation: Oscar.
- **Look:** the same design as hers, but perfect, vector-like and shiny, with no hand-drawn lines.
- **Behavior:** to reach her, Ollie has to step on the 5 floor buttons of set 5, which open the archive gate. When Ollie walks in, the gate closes, the lights go out and memories 1 to 3 come out of the screens: The Replacement is drawn with them.
- **Rule:** ink stains her and blinds her for 3 seconds. Blinded, dizzy or hit from behind without seeing Ollie, any ink or correction fluid hit takes one of her lives. If she is chasing Ollie and facing her, she blocks the ink, except right after attacking.
- **Lives and acts:** 3 lives, one for each memory she stole; with each hit, a memory leaves her and goes back to its projector. Act 1, she hunts you: in the dark, she acts like a guard, but sees farther and is faster; she undoes the first hit with Ctrl+Z, and after that she jumps every 6 seconds and throws her spear from afar. Act 2, she copies herself: 4 fake copies appear next to the real one; any hit pops a fake one, and if the real one isn't hit in time, she copies herself again. Act 3, she breaks: she charges, and if she crashes into a wall she is dizzy for 3 seconds. At the start of each act a card says what to do, and the dialogue waits for a key press. Values will be tuned during testing.
- **Health bar:** at the top of the screen, split into 3 parts, one per life.
- **Ending:** with no memories left, she falls to her knees. Ollie presses E on projector 4 and shows her last frame, the only memory that never aired and that, for that reason, she couldn't copy. The Replacement falls and breaks apart into pixels and the vault opens.

```vitrina-doble
assets/img/personajes/reemplazo-final.png | The Replacement: final in-game design and rig with her spear (Oscar)
assets/img/personajes/reemplazo-referencia-ia.png | Initial concept reference: Ollie "perfected" by AI
```

> [!ia] This image was generated with AI from Ollie's design. That is exactly why it works as a reference for The Replacement: it is the perfect, soulless version. Final design and animation: Oscar.
