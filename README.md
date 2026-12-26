# COMX-35 Ports

Games and programs ported to, or recreated for, the **COMX-35**, the 1983 RCA CDP1802-based home computer. The collection has two parts:

- **InfoCom/** — a Z-machine (version 3) interpreter for the COMX-35, plus 18 Infocom text adventures prepared as story disks for it.
- **AI Generated/** — new COMX-35 versions of classic games and programs, written with AI assistance. Each project includes documentation where available.

Everything runs in the [Emma 02](https://www.emma02.hobby-site.com/) emulator, and on real COMX-35 hardware (PAL or NTSC) with a disk drive, or by tape through a cassette interface.

---

`.comx` files are in the standard COMX-35 program format used by Emma 02. They can be loaded in the emulator, from disk, or by tape with `PLOAD`.

---

## AI Generated projects

### Acey Ducey (`AI Generated/Acey Ducey/`)

A COMX-35 implementation of the classic Acey Ducey card betting game, written in 1802 machine code with A18 assembly syntax.

- **Files:** assembly source (`ACEYDUCEY.ASM`), executable (`ACEYDUCEY.comx`), and `ACEYDUCEY_Guide.pdf`.
- **To run:** load `ACEYDUCEY.comx` and call `@4500`.
- See `ACEYDUCEY_Guide.pdf` for the player guide.

<img width="360" height="324" alt="ACEYDUCEY_game" src="https://github.com/user-attachments/assets/4243f81a-c131-47f2-adda-bb171a9fed92" />


### Battle Ship (`AI Generated/Battle Ship/`)

Classic Battleship rules for the COMX-35, written in 1802 machine code with A18 assembly syntax.

- **Files:** assembly source (`BATTLESHIP.ASM`), executable (`BATTLESHIP.comx`), and `BATTLESHIP_Guide.pdf`.
- **To run:** load `BATTLESHIP.comx` and call `@4500`.
- See `BATTLESHIP_Guide.pdf` for the player guide.

  <img width="360" height="324" alt="BATTLESHIP_game" src="https://github.com/user-attachments/assets/ce7f3fa1-59f8-4dac-a703-e0e8786503c8" />

### Black Jack (`AI Generated/Black Jack/`)

A COMX-35 implementation of the classic blackjack card game, written in 1802 machine code with A18 assembly syntax.

- **Files:** assembly source (`BLACKJACK.ASM`), executable (`BLACKJACK.comx`), and `BLACKJACK_Guide.pdf`.
- **To run:** load `BLACKJACK.comx` and call `@4500`.
- See `BLACKJACK_Guide.pdf` for the player guide.

<img width="360" height="324" alt="BLACKJACK_game" src="https://github.com/user-attachments/assets/9ab28684-5e2b-4988-b349-23ecb62167ac" />

### Brick Blitz (`AI Generated/Brick Blitz/`)

A COMX-35 brick-breaking arcade game written in 1802 machine code. The directory includes assembly source (`BLITZ.ASM`), executable (`BLITZ.comx`), DOS and non-DOS disk images (`BLITZ_DOS.img` and `BLITZ_NODOS.img`), and `BRICK_BLITZ_Guide.pdf`.

- **To run:** load `BLITZ.comx` and call `@4500`.
- See `BRICK_BLITZ_Guide.pdf` for the player guide.

<img width="360" height="324" alt="BLITZ_game" src="https://github.com/user-attachments/assets/509e1307-132e-452e-a895-2d92411caf08" />

### Cave Rescue (`AI Generated/Cave Rescue/`)

An original cave-rescue action game based on H.E.R.O for the COMX-35. The directory includes assembly source (`CAVE.ASM`), executable (`CAVE.comx`), disk image (`CAVE.img`), and `CAVE_RESCUE_Guide.pdf`.

- **To run:** load `CAVE.comx` and call `@4500`.
- See `CAVE_RESCUE_Guide.pdf` for the player guide.
<img width="360" height="324" alt="CAVE_game" src="https://github.com/user-attachments/assets/6204f2ab-083e-488f-90f8-7bddd2ccb891" />

### Crater Run (`AI Generated/Crater Run/`)

A COMX-35 recreation of the arcade-style moon rover game like Moon Buggy. The directory includes assembly source, a `.comx` program, a disk image, and the `CRATER RUN Guide.pdf` player guide.

<img width="360" height="324" alt="CRATER_game" src="https://github.com/user-attachments/assets/07ea1ea4-456f-47e5-8da9-f1bdd1d9b006" />

### Drop Four (`AI Generated/Drop Four/`)

An original four-in-a-row strategy game for the COMX-35, written in 1802 machine code with A18 assembly syntax. Play against the computer at Easy, Normal, or Hard level, or compete with a second player.

- **Files:** assembly source (`DROPFOUR.ASM`), executable (`DROPFOUR.comx`), and `DROPFOUR Guide.pdf`.
- **To run:** load `DROPFOUR.comx`, then type `CALL(@4500)`.
- **Controls:** use the left and right arrow keys to select a column, and Space, Return, or Down to drop a piece. Press `M` to toggle sound and `Esc` to go back.
- See `DROPFOUR Guide.pdf` for the player guide.

<img width="360" height="324" alt="DROPFOUR_game" src="https://github.com/user-attachments/assets/5d962e86-2190-4523-ada2-23cfa73b936e" />

### Eleven (`AI Generated/Eleven/`)

An original sliding-tile puzzle for the COMX-35, written in 1802 machine code with A18 assembly syntax. The directory includes assembly source (`ELEVEN.ASM`), executable (`ELEVEN.comx`), and `ELEVEN_Guide.pdf`.

- **To run:** load `ELEVEN.comx` and call `@4500`.
- See `ELEVEN_Guide.pdf` for the player guide.

<img width="360" height="324" alt="ELEVEN_game" src="https://github.com/user-attachments/assets/b44820fc-049f-4217-a497-96a7f8546bd9" />


### Fortress Raid (`AI Generated/Fortress Raid/`)

An original altitude shooter similar to Zaxxon for the COMX-35. The directory includes assembly source (`FORTRAID.ASM`), executable (`FORTRAID.comx`), disk image (`FORTRAID.img`), and `FORTRESS RAID Guide.pdf`.
- **To run:** load `FORTRAID.comx` and call `@4500`.
<img width="360" height="324" alt="FORTRAID_game" src="https://github.com/user-attachments/assets/48fdd091-ca9d-4173-ad9e-6e9f81e40844"/>

### Gambit (`AI Generated/Gambit/`)

An original chess program for the COMX-35. The directory includes assembly source (`GAMBIT.ASM`), executable (`GAMBIT.comx`), disk image (`GAMBIT.img`), and `GAMBIT_Guide.pdf`.

- **To run:** load `GAMBIT.comx` and call `@4500`.
- See `GAMBIT_Guide.pdf` for the player guide.
<img width="360" height="324" alt="GAMBIT_game" src="https://github.com/user-attachments/assets/83cbcee4-99f3-4e08-8c78-824ad2f65432" />

### Gammon (`AI Generated/Gammon/`)

A COMX-35 backgammon game. The directory includes assembly source (`GAMMON.ASM`), executable (`GAMMON.comx`), disk image (`GAMMON.img`), and `GAMMON_Guide.pdf`.

- **To run:** load `GAMMON.comx` and call `@4500`.
- See `GAMMON_Guide.pdf` for the player guide.

<img width="360" height="324" alt="GAMMON_game" src="https://github.com/user-attachments/assets/35831df9-d7c5-4deb-a927-e502e9a3ffe8" />

### Glide Slope (`AI Generated/Glide Slope/`)

A COMX-35 Orbiter landing simulator. The directory includes assembly source (`GLIDE.ASM`), BASIC source (`GLIDE.BAS`), executable (`GLIDE.comx`), and `GLIDE_SLOPE_Manual.pdf`.

- **To run:** load `GLIDE.comx` and call `@4500`.
- See `GLIDE_SLOPE_Manual.pdf` for the player manual.
- 
<img width="360" height="324" alt="GLIDE_game" src="https://github.com/user-attachments/assets/6d5582cc-630a-40c9-b05e-899327796bbe" />


### Grand Circuit (`AI Generated/Grand Circuit/`)

A COMX-35 racing game inspired by Formula 1, with qualifying and Grand Prix modes, a 2-player mode, live timing, track selection, pit stops, and 7 weather types.

- **Files:** assembly source (`CIRCUIT.ASM`), executable (`CIRCUIT.comx`), disk image (`CIRCUIT.img`), and `GRAND CIRCUIT Guide.pdf`.
- **To run:** load `CIRCUIT.comx` and call `@4500`.
- See `GRAND CIRCUIT Guide.pdf` for the player guide.

<img width="360" height="324" alt="CIRCUIT_game" src="https://github.com/user-attachments/assets/958a2652-8ea1-4f2b-aa69-eec7f152c9b8" />


### Grave Knight (`AI Generated/Grave Knight/`)

An original knight-and-ghouls action game for the COMX-35, written in 1802 machine code with A18 assembly syntax.

- **Files:** assembly source (`GRAVE.ASM`), executable (`GRAVE.comx`), DOS disk image (`GRAVE_DOS.img`), non-DOS disk image (`GRAVE_NODOS.img`), and `GRAVE KNIGHT Guide.pdf`.
- **To run:** load `GRAVE.comx` and call `@4500`.
- See `GRAVE KNIGHT Guide.pdf` for the player guide.

<img width="360" height="324" alt="GRAVE_game" src="https://github.com/user-attachments/assets/bbbd816e-56f9-4dbd-b915-f94c3be1ff61" />


### Hexspore (`AI Generated/Hexspore/`)

An original hex-board strategy game for the COMX-35, written in 1802 machine code with A18 assembly syntax. Red and green colonies compete for the honeycomb: grow a spore into an adjacent cell or leap two cells, converting enemy spores around the landing cell.

- **Files:** assembly source (`HEXSPORE.ASM`), executable (`HEXSPORE.comx`), and `HEXSPORE_Guide.pdf`.
- **To run:** load `HEXSPORE.comx` and call `@4500`.
- **Controls:** arrow keys move the cursor, Space or Return selects a spore and destination, and Esc cancels. Press `M` to toggle sound.
- **Modes:** one player (you are red) or two players, with Easy, Normal, and Hard difficulty levels.
- See `HEXSPORE_Guide.pdf` for the player guide.

<img width="360" height="324" alt="HEXSPORE_game" src="https://github.com/user-attachments/assets/75468afc-d28b-4d80-a498-e1637ba1df6a" />


### Iron Trail (`AI Generated/Iron Trail/`)

A COMX-35 strategy or simulation-style game written in 1802 machine code. The directory includes assembly source (`TRAIL.ASM`), executable (`TRAIL.comx`), DOS and non-DOS disk images (`TRAIL_DOS.img` and `TRAIL_NODOS.img`), and `IRON_TRAIL_Guide.pdf`.

- **To run:** load `TRAIL.comx` and call `@4500`.
- See `IRON_TRAIL_Guide.pdf` for the player guide.

<img width="360" height="324" alt="TRAIL_game" src="https://github.com/user-attachments/assets/565c3445-023a-42e4-a831-68f03dacb2d7" />

### Jumpman (`AI Generated/Jumpman/`)

A COMX-35 climbing and bomb-defusing game for NTSC systems with 32 KB RAM, with 30 levels of girders, ladders, and ropes. The directory includes assembly source (`JUMPMAN.ASM`), executable (`JUMPMAN.comx`), DOS and non-DOS disk images (`JUMPMAN_DOS.img` and `JUMPMAN_NODOS.img`), and `JUMPMAN_Guide.pdf`.

- **To run:** load `JUMPMAN.comx` and type `RUN`, or boot a disk image and run `JUMPMAN`.
- See `JUMPMAN_Guide.pdf` for the player guide and controls.

<img width="360" height="324" alt="JUMPMAN_game" src="https://github.com/user-attachments/assets/4e2171c3-3ab6-4a55-9ec5-de5d243841b1" />


### Lander (`AI Generated/Lander/`)

A lunar-landing game for the COMX-35. The directory includes assembly source (`LANDER.ASM`), executable (`LANDER.comx`), and `LANDER_Guide.pdf`.

- **To run:** load `LANDER.comx` and follow the instructions in `LANDER_Guide.pdf`.
- See `LANDER_Guide.pdf` for the player guide.

<img width="360" height="324" alt="LANDER_game" src="https://github.com/user-attachments/assets/d4406131-3c29-419b-bbfa-13e0203cb9f1" />

### Lantern Deep (`AI Generated/Lantern/`)

A machine-code cave platformer similar to Pitfall. Explore 8 wide by 29 deep rooms of ledges, ladders, an underground river and a balloon ride. Collect gold and light lanterns while avoiding hazards.

- Controls are the cursor keys, joystick or WASD.
- `M` toggles music, `E` toggles sound effects, and `Esc`/`Q` quits to BASIC.
- **To run:** load `LANTERN.comx` and type `RUN`.
- See `Lantern_Deep_Players_Guide.pdf` for the full guide.

<img width="360" height="324" alt="LANTERN_game" src="https://github.com/user-attachments/assets/80818868-3789-4b7d-9bec-13db5350f837" />

### Lily Leap (`AI Generated/Lily Leap/`)

A colorful arcade Frogger-like game for the COMX-35 in which the player leaps between lily pads, avoiding hazards and gathering collectibles.

- **Files:** assembly source (`LILY LEAP.ASM`), executable (`LILY LEAP.comx`), disk image (`LILY LEAP.img`), and `LILY LEAP Guide.pdf`.
- **To run:** load `LILY LEAP.comx` and call `@4500`.
- See `LILY LEAP Guide.pdf` for the player guide.

<img width="360" height="324" alt="LILYLEAP_game" src="https://github.com/user-attachments/assets/c236387c-4bc7-4cfc-9575-013265c0326f" />

### COMX-35 Life in Color (`AI Generated/Life/`)

Conway's Game of Life on a 40 × 23 grid, with colors indicating how long each cell has remained alive.

- **To run:** load `Life.comx`, then type `CALL(@4500)`.
- `PRINT PEEK(@4500)` should return 248 if the program loaded correctly.
- **Keys:** `1` new random pattern · `2` cycle background color · `0` show/hide generation counter · `3` color on/off · `RESET` back to BASIC.
- See `Life_User_Guide.pdf` for the full guide.

<img width="360" height="324" alt="LIFE_game" src="https://github.com/user-attachments/assets/e6f2f858-7009-4229-9755-7b6aa922d396" />


### Lunar (`AI Generated/Lunar/`)

A lunar-landing BASIC program for the COMX-35. The directory includes BASIC source (`LUNAR.BAS`), executable (`LUNAR.comx`), and disk image (`LUNAR.img`).

- **To run:** load `LUNAR.comx` and type `RUN`.

<img width="360" height="324" alt="LUNAR_game" src="https://github.com/user-attachments/assets/dbeb51e0-1908-4642-ad44-883eb4b2463e" />


### Manic Miner (`AI Generated/Manic Miner/`)

A COMX-35 recreation of **Manic Miner**. The directory contains the executable `MANIC.comx` and `Manic_Miner_COMX_Guide.pdf`.

<img width="360" height="324" alt="MANIC_game" src="https://github.com/user-attachments/assets/04e2db0a-45a0-4268-938f-8ff3eadce32a" />


### Marble Solitaire (`AI Generated/Marble Solitaire/`)

A COMX-35 implementation of classic marble solitaire, written in 1802 machine code with A18 assembly syntax. Choose from eight board layouts: Classic, Cross, Plus, Fireplace, Pyramid, Arrow, Diamond, and European.

- **Files:** assembly source (`MARBLES.ASM`), executable (`MARBLES.comx`), and `MARBLES_Guide.pdf`.
- **To run:** load `MARBLES.comx`, then type `CALL(@4500)`.
- **Controls:** arrow keys move the cursor, Space picks a marble and its destination hole, `U` undoes a move, `R` restarts, `M` toggles sound, and `Esc` cancels or exits.
- See `MARBLES_Guide.pdf` for the player guide.

<img width="360" height="324" alt="MARBLES_game" src="https://github.com/user-attachments/assets/cf6adb47-4b29-4b33-8473-0e469e71d62b" />


### Mine Field (`AI Generated/Mine Field/`)

An original mine-clearing game for the COMX-35, written in 1802 machine code with A18 assembly syntax.

- **Files:** assembly source (`MINEFIELD.ASM`), executable (`MINEFIELD.comx`), and `MINEFIELD_Guide.pdf`.
- **To run:** load `MINEFIELD.comx`, then type `CALL(@4500)`.
- See `MINEFIELD_Guide.pdf` for the player guide.
  
<img width="360" height="324" alt="MINEFIELD_game" src="https://github.com/user-attachments/assets/486b7060-f0aa-4890-adea-fac536c7b643" />


### Nine Lives (`AI Generated/Nine Lives/`)

An original climbing game for the COMX-35 NTSC system with 32 KB RAM. Play as a ginger cat climbing a brick apartment building, entering lit windows, and completing rooms before time runs out.

- **Files:** assembly source (`NINE.ASM`), executable (`NINE.comx`), and `NINE_Guide.pdf`.
- **Rooms:** Kitchen, Yarn, and Laser, each with a 60-second clock and a floor hazard.
- **To run:** load `NINE.comx`, then type `RUN`, or boot a disk and run `NINE`.
- See `NINE_Guide.pdf` for controls, gameplay, scoring, and loading instructions.

<img width="360" height="324" alt="NINE_game" src="https://github.com/user-attachments/assets/5719f08e-ea7c-40d0-8821-34542d3daa4e" />

### Oil Rig (`AI Generated/Oil Rig/`)

An original oil-rig platform game for the COMX-35, with new code, graphics, and sound. The directory includes assembly source (`OILRIG.ASM`), executable (`OILRIG.comx`), and `OILRIG_Guide.pdf`.

- **To run:** load `OILRIG.comx` and call `@4500`.
- See `OILRIG_Guide.pdf` for the player guide.

<img width="360" height="324" alt="OILRIG_game" src="https://github.com/user-attachments/assets/aeef3959-5631-4575-8af1-7f0de05295a7" />


### Orbital War (`AI Generated/Orbital War/`)

A COMX-35 space strategy game. The directory includes assembly source, executable, disk image, and player guide.

<img width="360" height="324" alt="ORBWAR_game" src="https://github.com/user-attachments/assets/b7396361-e7a1-459f-9134-efe4cc85c1b2" />


### The Oregon Trail (`AI Generated/Oregon Trail/`)

Two COMX-35 BASIC versions:

- **`OT1978.comx`** recreates the 1978 classic text version.
- **`OT1990.comx`** recreates the 1990 MECC DOS version 2.0.

**To run:** load the file and type `RUN`.

<img width="360" height="324" alt="OT1978_game" src="https://github.com/user-attachments/assets/274bf015-250e-438f-bed2-95735a0b5643" />


### Patience (`AI Generated/Patience/`)

A COMX-35 solitaire card game written in 1802 machine code with A18 assembly syntax. The directory includes assembly source (`PATIENCE.ASM`), executable (`PATIENCE.comx`), and `PATIENCE_Guide.pdf`.

- **To run:** load `PATIENCE.comx`, then type `CALL(@4500)`.
- See `PATIENCE_Guide.pdf` for the player guide.

<img width="360" height="324" alt="PATIENCE_game" src="https://github.com/user-attachments/assets/1b747a22-7874-43bb-a405-65699a15ee3f" />


### Pinball (`AI Generated/Pinball/`)

A COMX-35 pinball arcade game written in 1802 machine code with A18 assembly syntax. The directory includes assembly source (`PINBALL.ASM`), executable (`PINBALL.comx`), and `PINBALL_Guide.pdf`.

- **To run:** load `PINBALL.comx`, then type `CALL(@4500)`.
- See `PINBALL_Guide.pdf` for the player guide.

<img width="360" height="324" alt="PINBALL_game" src="https://github.com/user-attachments/assets/e6173c5c-2cf0-4490-b3b9-c524162a8a01" />

### Ricochet (`AI Generated/Ricochet/`)

An original COMX-35 brick-breaker written in 1802 machine code with A18 assembly syntax. The directory includes assembly source (`RICOCHET.ASM`), executable (`RICOCHET.comx`), and `RICOCHET_Guide.pdf`. Ricochet is also included in the updated `GAMES3_DOS.img` and `GAMES3_NODOS.img` disk compilations.

- **To run:** load `RICOCHET.comx` and type `CALL(@4500)`.
- See `RICOCHET_Guide.pdf` for the player guide.

<img width="360" height="324" alt="RICOCHET_game" src="https://github.com/user-attachments/assets/18e414f1-8342-46ad-9f8f-1356fa365d11" />


### Rotor Rescue (`AI Generated/Rotor Rescue/`)

A COMX-35 rescue action game. The directory includes assembly source (`ROTOR.ASM`), executable (`ROTOR.comx`), DOS disk image (`ROTOR_DOS.img`), non-DOS disk image (`ROTOR_NODOS.img`), and `ROTOR Rescue Guide.pdf`.

<img width="360" height="324" alt="ROTOR_game" src="https://github.com/user-attachments/assets/ff371d06-3b28-46a2-b9fa-92911bd2e457" />

### ScrambleX (`AI Generated/ScrambleX/`)

An original scrolling soldier action game for the COMX-35, written in 1802 machine code with A18 assembly syntax. The directory includes assembly source (`SCRAMBLEX.ASM`), executable (`SCRAMBLEX.comx`), DOS and non-DOS disk images (`SCRAMBLEX_DOS.img` and `SCRAMBLEX_NODOS.img`), and `SCRAMBLEX Guide.pdf`.

- **To run:** load `SCRAMBLEX.comx` and call `@4500`.
- See `SCRAMBLEX Guide.pdf` for the player guide.

<img width="360" height="324" alt="SCRAMBLEX_game" src="https://github.com/user-attachments/assets/f1346b9b-fa44-4aa2-9066-8599024e888c"/>


### Snake (`AI Generated/SNAKE/`)

A COMX-35 Snake arcade game written in 1802 machine code. The directory includes assembly source (`SNAKE.ASM`), executable (`SNAKE.comx`), DOS and non-DOS disk images (`SNAKE_DOS.img` and `SNAKE_NODOS.img`), and `SNAKE Guide.pdf`.

- **To run:** load `SNAKE.comx` and call `@4500`.
- See `SNAKE Guide.pdf` for the player guide.

<img width="360" height="324" alt="SNAKE_game" src="https://github.com/user-attachments/assets/73594f32-c051-4c4b-b942-c4885d817e1e" />

### Space Rocks (`AI Generated/Space Rocks/`)

An original rock-blasting arcade game for the COMX-35, written in 1802 machine code using A18 assembly syntax. The directory includes source (`SPROCKS.ASM`), executable (`SPROCKS.comx`), disk image (`SPROCKS.img`), and `SPROCKS_Guide.pdf`.

- **To run:** load `SPROCKS.comx` and call `@4500`.
- See `SPROCKS_Guide.pdf` for the player guide.

<img width="360" height="324" alt="SPROCKS_game" src="https://github.com/user-attachments/assets/54e11626-a216-4776-9791-dc591e3baef9" />

### Star Fall (`AI Generated/Star Fall/`)

An original COMX-35 space shooter with new code, graphics, and sound. The directory includes assembly source (`STARFALL.ASM`), executable (`STARFALL.comx`), and `STARFALL_Guide.pdf`.

- **To run:** load `STARFALL.comx`, then type `CALL(@4500)`.
- See `STARFALL_Guide.pdf` for gameplay instructions.

<img width="360" height="324" alt="STARFALL_game" src="https://github.com/user-attachments/assets/6b68e116-b2c2-45a1-b618-de3e1e2cc95c" />


### Star Legion (`AI Generated/Star Legion/`)

A COMX-35 space strategy and exploration program. The directory includes assembly source (`LEGION.ASM`), executable (`LEGION.comx`), disk image (`LEGION.img`), and `STAR LEGION Guide.pdf`.

- **To run:** load `LEGION.comx` and type `RUN`, or use `LEGION.img` in a disk drive.
- See `STAR LEGION Guide.pdf` for gameplay instructions.
<img width="360" height="324" alt="LEGION_game" src="https://github.com/user-attachments/assets/c99a00eb-daf2-4eaa-8271-7afd21e1bad2" />

### Super Star Trek (`AI Generated/Super Trek/`)

A COMX-35 BASIC version of the 1978 **Super Star Trek**. It includes `SSTREK.comx`, the BASIC source `SSTREK.BAS`, and `SSTREK_Instructions.pdf`.

- **To run:** load `SSTREK.comx` and type `RUN`, or run it from BASIC after loading.
- See `SSTREK_Instructions.pdf` for the full command reference.

<img width="360" height="324" alt="SSTREK_game" src="https://github.com/user-attachments/assets/f0b91270-c597-4220-a654-ca82f33f613a" />


### Tail Wind (`AI Generated/Tail Wind/`)

A COMX-35 flight-themed game similar to 1942. The directory includes assembly source (`TAIL WIND.ASM`), executable programs (`TAIL WIND.comx` and `TailWind.comx`), a disk image (`TAIL WIND.img`), and `TAIL WIND Guide.pdf`.

- **To run:** load `TAIL WIND.comx` and follow the instructions in `TAIL WIND Guide.pdf`.

<img width="360" height="324" alt="TAILWIND_game" src="https://github.com/user-attachments/assets/1aae953b-ee68-439a-ae8f-815727e2507e" />


### Time Pilot (`AI Generated/Time Pilot/`)

A COMX-35 recreation of **Time Pilot**, in which the player flies through time from 1910 to 2001. The directory includes assembly source (`TIMEPILOT.ASM`), the executable (`TIMEPILOT.comx`), and `TIMEPILOT_Guide.pdf`.

- **To run:** load `TIMEPILOT.comx`, then call `@4500`. Press `Space` to start. Use `Left` and `Right` to turn, `Space` to fire, `A` to toggle auto-fire, `M` to toggle sound, and `Esc` to quit.
- Destroy 32 planes to call the boss, then destroy the boss to advance to the next era.

<img width="360" height="324" alt="TIMEPILOT_game" src="https://github.com/user-attachments/assets/c24262dc-bc55-4d68-b6be-ed80133cd724" />


### The Hobbit (`AI Generated/The Hobbit/`)

A COMX-35 port of **The Hobbit**, including `HOBBIT.comx`, `HOBBIT.img`, and `The_Hobbit_COMX_Guide.pdf`.

<img width="360" height="324" alt="HOBBIT_game" src="https://github.com/user-attachments/assets/1cecab29-9f2f-453d-bc2b-e27e2e223702" />


### Trek (`AI Generated/Trek/`)

A COMX-35 version of **Trek**, with assembly source (`TREK.ASM`), executable (`TREK.comx`), disk image (`TREK.img`), and `TREK Guide.pdf`.

<img width="360" height="324" alt="TREK_game" src="https://github.com/user-attachments/assets/0049974e-379e-4197-84d3-8c8e5477eca3" />


---

## Requirements

- **Emulator:** [Emma 02](https://www.emma02.hobby-site.com/) with a COMX-35 (PAL or NTSC) configuration.
- **Real hardware:** a COMX-35 with sufficient RAM; AI-generated disk programs may require a disk drive.
- `.comx` programs can also be loaded from tape with `PLOAD` through a cassette interface.
- `.hfe` are disk images ready to write with greaseweazle.

---

## Legal

The Infocom games are copyright their original rights holders (Infocom / Activision). Super Star Trek is based on the 1978 public BASIC source and is included as a freely distributable recreation.
