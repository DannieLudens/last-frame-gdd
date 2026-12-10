# Gameplay

## Gameplay summary

### Brief

One player controls Ollie from a high-angle camera. In each of the 5 sets, her goal is to find the set's tape and reach the exit door without being erased. The obstacles are AI cartoons that patrol with sight, hearing and "smell" (they follow the ink trail when she is hurt), security cameras and spotlights. The tactics are hiding in the dark, moving crouched, avoiding noise, creating distractions and, when needed, attacking with the ink pen or the correction fluid.

### Detailed

Each set is a maze of giant-scale props. The AI cartoons follow patrol routes and have three states: patrol, investigate (when they hear a noise, see something odd or find an ink trail) and chase (when they see her). If an enemy hits Ollie, she loses one of her 3 hearts and bleeds ink: for about 6 seconds she leaves a trail that enemies can follow, even if she hides. With no hearts left, she is erased: she can retry the set up to 2 times before the game over.

**One minute of play:** the player waits crouched behind a box while an enemy walks by. She sees the set's tape on the other side of an area lit by a spotlight. She throws an ink drop at a can far away: the enemy goes to investigate the noise and then looks toward where the shot came from. She uses that moment to cross through the shadows, but steps on pencil shavings; another enemy arrives and hits her with its eraser, trying to erase her. She loses a heart and starts bleeding ink, and the enemy follows her trail. She swaps to the correction fluid with Q, circles some boxes until the trail dries, sneaks up from behind and erases the enemy with one hit. She picks up the tape and a frame from her past appears: her acting as a cowgirl in her old show.

Ink is scarce: it carries over from one set to the next and is refilled with inkwells. Taking out enemies is possible, but sneaking past unseen is usually safer and faster.

## Modes

- **Single player (bootcamp scope):** a 5-set campaign: set 1 is the tutorial, sets 2, 3 and 4 are played in order and set 5 is the finale against The Replacement. This is the mode being built and shown in the pitch.
- **Multiplayer (planned, outside the current scope):** the team will look at how to add it once the core mechanics are ready. The idea is a co-op mode: several forgotten cartoons, each with its own tape and story, escape together. Nobody wants to be forgotten.

## Victory and defeat conditions

- **Winning a set:** pick up the set's tape and reach the exit door. The door only opens with the tape of the current set.
- **Winning the game:** clear the 5 sets and defeat The Replacement in the set of potential ideas to go back on the air.
- **End of the fight:** after beating The Replacement, Ollie picks up the last tape (the only one in set 5) and goes through the vault into a cinema room. There she puts her tapes in the projector, sees the set results and the final cutscene starts.
- **Defeat:** losing all 3 hearts. Ollie is erased, everything goes dark and the defeat screen appears, where she can retry the set or quit. She has 2 retries per set; if she uses them up or quits, the results are shown and she goes back to the main menu. When she retries, the set starts over with 3 hearts and the ink she came in with, and she looks for the tape again. She also loses if time runs out: sets 2, 3 and 4 give her 3 minutes before the door is sealed and everything falls into oblivion. Set 1 and set 5 have no limit. Times will be tuned after testing.
- **Results:** when she leaves a set through its door, the game pauses and shows, one by one, the time, how many times Ollie was seen, the enemies erased and the hearts lost. Then a stamp drops with the grade, from S to D, and a short line. Each time she is seen adds 2 points, and each enemy erased and each heart lost add 1: 0 points is S, up to 2 is A, up to 4 is B, up to 7 is C and more is D. The time is shown but does not count. In set 1 erased enemies do not count, because that is where the player learns to erase them, and erasing The Replacement never counts. From the panel the player can continue or retry the set, which spends one of its 2 retries. The points will be tuned after testing. After set 5, a short cutscene plays: with all her memories recovered, Ollie is the most complete cartoon in the studio and they put her on the air live.

## Core loop

The loop that repeats in every set:

1. **Observe:** read patrols, cameras, lights and noisy floors from the shadows.
1. **Plan:** choose a route, distract with noise or a shot, or set up an attack from behind.
1. **Move:** advance crouched or run between dark areas, avoiding spotlights and noisy shavings.
1. **React:** if she is seen or hit, run away, lead enemies away from her trail, shoot ink or swap to the correction fluid.
1. **Collect:** take the set's tape, inkwells (ammo) and hearts to recover health.
1. **Advance:** go through the door to the next set.

```mermaid
flowchart LR
  A[Observe from the shadows] --> B[Plan a route or a distraction]
  B --> C[Move crouched or run]
  C --> D{Was she seen or hit?}
  D -- No --> E[Pick up the tape, ink or hearts]
  D -- Yes --> F[Run, lose the trail or attack]
  F --> E
  E --> G{Has the tape and reached the door?}
  G -- No --> A
  G -- Yes --> H[Next set]
```

## Core mechanics

Numbers are starting values and will be tuned during testing.

### Movement and noise

#### Details

Ollie walks silently with WASD, runs with Shift (fast but noisy) and crouches by holding Space or toggling with C (slow, quiet and with a smaller detection range). Pencil shavings on the floor make noise when stepped on. Each noise has a radius, and enemies inside it go to investigate where it came from. Running is tiring: Ollie can run for about 4 seconds in a row; when she runs out, she can't run again until she gets part of her energy back, which refills in 2.5 seconds without running.

#### Implementation

PlayerController with CharacterController and the Input System. Running emits a noise event with an 8 m radius, and shavings, 6 m. Noise detection uses Senses 3 (set up by Sebas, to be confirmed) or, if needed, a custom NoiseSystem that alerts the EnemyAI inside the radius. PlayerMovement tracks the energy for running (Stamina01): it drops over 4 s of running and refills in 2.5 s without running; when it runs out, IsTired stops her from running until it reaches 35%.

### Light and darkness

#### Details

Dark areas hide Ollie; spotlights expose her and make her visible from farther away. She has no light of her own and does not emit any. The big plants in sets 3 and 5 also hide her; crouched inside one, cameras can't see her.

#### Implementation

Light and shadow zones as trigger volumes (LightZone) with an exposure value from 0 to 1 that multiplies the enemy's sight range. (Senses 3 can handle light as a detection modifier.)

### Hearts and ink trail

#### Details

Ollie has 3 hearts, shown in the HUD. Each enemy hit takes one and makes her bleed ink: for about 6 seconds she leaves a trail of drops on the floor that enemies can follow. Hiding does not remove the trail; to lose them she has to get away while the drops dry, or face them. Hearts spread across the sets give one back. With 0 hearts she is erased: she can retry the set up to 2 times before the game over.

#### Implementation

PlayerHealth (3 hearts) publishes OnHeartsChanged. InkTrail drops a trail point every 0.3 s while she bleeds, and each point disappears after 6 s. Enemies can follow the points with the smell sense of Senses 3 or with a TrailFollower component that goes to the most recent point in view.

### Enemies: AI cartoons

#### Details

Cartoons laser-printed on paper, always smiling (a fake smile). They patrol, investigate noises, follow ink trails and chase Ollie to hit her with their eraser. They do not use firearms. Since they are made of paper, one ink drop dissolves them: they shake, melt dripping purple ink and leave a puddle. The correction fluid instead covers them with two passes of correction tape that peel off in little pieces. There are at least 3 enemies per set; the final number will be tuned during testing.

#### Implementation

EnemyAI with a NavMeshAgent and a state machine: Patrol, Investigate, Chase and Stunned (stained). Perception with Senses 3 (sight, hearing, smell). One ink drop takes them out; the correction fluid does it with one stealth hit, or two if it isn't one.

### Weapons: ink pen and correction fluid

#### Details

Ollie carries two weapons and swaps between them with Q. With the pen equipped, left click throws an ink drop in an arc toward the mouse: one hit dissolves the enemy. Ammo is limited: she can hold 3 drops, they carry over from one set to the next and are refilled with inkwells, which are scarce: 8 across the 5 sets, plus 3 in The Replacement's arena that come back after 15 seconds. Shooting makes noise: the enemy looks at what was hit and then investigates where the shot came from. A drop on a camera blinds it for 2 to 3 seconds. The drop flies stretched out, with a purple trail; on a hit it splashes, and on a miss it leaves a stain on the floor or the wall that lasts about 8 seconds.

With the correction fluid equipped, left click is a melee hit. From behind, crouched and unseen, it takes out the enemy in one hit. If the enemy has already seen her, or if she hits it from the front or standing up, it takes two hits: the first one freezes it for a second and the second one erases it. Correction fluid hits make no noise. There is a cooldown between hits so the attack can't be spammed.

#### Implementation

WeaponSwitcher swaps between InkPen and CorrectorMelee with the Q action of the Input System. InkPen gets the point on the floor with a raycast from the mouse, calculates the arc and launches an InkProjectile with a Rigidbody that deals damage and emits noise on impact. CorrectorMelee checks whether the attack comes from behind (more than 120° from the enemy's front) and whether the enemy is alert; if it is not a stealth hit, the guard needs 2 hits (m_openHitsToErase) and the first one freezes it for 1 s. Proposed starting ammo: 5 drops.

### Security cameras

#### Details

They sweep the area with a cone. If they detect Ollie, an alarm goes off and calls the nearest enemy. They can't be destroyed: ink blinds them for 2 to 3 seconds, although it is usually better to hide while they look the other way and save ink.

#### Implementation

SecurityCamera rotates between two angles and uses Senses 3 sight. When it detects her, it publishes OnAlarm(position) and the GameManager sends the nearest enemy to investigate.

### Tapes, doors and set order

#### Details

Each set has a single tape, the most valuable item in the game. Picking it up shows a frame from Ollie's past (for example, acting as a cowgirl); if there is time, it will be a short animation of the memory. The HUD counts the tapes (x/5). The tape is required: without it, the set's door won't open. Each set's door leads to the next one: after set 1 come sets 2, 3 and 4, in that order, and set 5 with The Replacement comes last.

#### Implementation

MemoryTape (derived from Collectible) reads its image, or its animation if there is one, from a MemoryData ScriptableObject. The GameManager stores the fixed order of the sets; SetDoor calls LoadNextSet(). The scene manager handles entering and leaving each set and going back to the main menu after a game over.
