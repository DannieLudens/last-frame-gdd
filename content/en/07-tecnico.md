# Technical

## Screens

Screen flow: main menu; game (sets 1 to 5, in order); pause with access to options or back to the menu; memory when a tape is picked up; defeat when she loses all 3 hearts or runs out of time, with 2 retries per set or back to the main menu; results with an S to D grade when she leaves each set, to continue or retry; ending cutscene and credits.

```mermaid
flowchart TD
  Z[Splash] --> A[Main menu]
  A -->|Play| B[Prologue: the last frame]
  A --> O[Options]
  A --> C[Credits]
  B --> J[Game: current set]
  J -->|P or Esc| P[Pause]
  P -->|Resume| J
  P -->|Options| O
  P -->|Quit| A
  J -->|Picks up the tape| R[Memory]
  R --> J
  J -->|Loses 3 hearts or time runs out| G[Defeat]
  G -->|Retry: 2 per set| J
  G -->|No retries left or Quit| A
  J -->|Leaves through the door| S[Set results: S to D grade]
  S -->|Continue or Retry| J
  S -->|After set 5| F[Ending cutscene]
  F --> C
```

### Title screen

Stage framed by theater curtains, a warm spotlight on Ollie holding her pen, and the Last Frame logo. Parchment-ribbon buttons: Play, Options and Credits (plus Quit on desktop).

### In game

Minimal HUD:

- hearts (up to 3);
- inkwell with the available ink: a jar that empties and fills, with no numbers;
- tapes recovered (x/5);
- stealth eye (how visible she is);
- energy for running: a ring around the eye, only when it isn't full;
- time left in the set (only in sets 2, 3 and 4; red and blinking in the last minute);
- equipped weapon (pen or correction fluid).

#### Inventory

- There is no inventory screen. Whatever she picks up shows directly in the HUD.

#### Combat

- Ollie has up to 3 hearts.
- Each enemy hit takes a heart and makes her bleed ink for about 6 seconds. With 0 hearts she is erased: she can retry the set up to 2 times; after that it is game over and back to the main menu.
- The melee attack (correction fluid) takes out the enemy in one hit if she attacks from behind, crouched and unseen; otherwise it takes two hits.
- The ranged attack (pen) uses ink, which is very limited (she can hold 3 drops). Ammo doesn't reset: it carries over from one set to the next.

#### Pickups

Three kinds of pickups spread across the rooms:

- **Inkwell:** refills the available ink.
- **Heart:** gives back one heart.
- **Tape:** one per set; shows a memory, adds to the tape counter and opens the set's door.

### Options menu

Music volume, sound effects volume, fullscreen or windowed, and a controls view. Proposal: language (Spanish or English).

### Credits

- Juan Sebastián Gravini Contreras: project manager, programmer and sound designer.
- Daniel Esteban Ardila Alzate: programmer and UX.
- Oscar Alberto Pinedo Camacho: game artist.
- Laura Muñoz Perez: UI/UX.
- Also: Unity packages, fonts (Caprasimo and DynaPuff, OFL license), sounds and music with their licenses, and the AI use statement.

## Game engine

Unity 6. It is the bootcamp's engine and the one the team knows; it has NavMesh for enemy AI, the Input System for controls, and it exports to WebGL to publish on itch.io. It relies on Asset Store packages: Senses 3 (enemy perception) and Flat Kit (toon shading and cartoon outline).

## Controls

**Move:** WASD

- Moves Ollie in four directions. Walking makes no noise.

**Run:** Shift (hold)

- Increases speed and makes noise that nearby enemies can hear. When released, she walks again.

**Crouch:** Space (hold) or C (toggle). Ctrl is not used because in the browser Ctrl + W closes the tab

- Lowers speed, noise and the range at which enemies detect her.

**Attack:** Left click

- With the pen: throws an ink drop in an arc toward the mouse. Uses ink.
- With the correction fluid: melee hit. From behind and unseen, it takes out the enemy in one hit; otherwise, in two.

**Swap weapon:** Q

- Switches between the ink pen and the correction fluid.

**Interact:** E

- Picks up inkwells, hearts and the tape.

**Pause:** P or Esc (in the browser's fullscreen, Esc only exits fullscreen)

- Pauses and resumes the game. From the pause menu the player can go back to the main menu.

**Aim:** Mouse (x and y position)

- Aims the ink shot.
