# Python-Lager (Python Warehouse)

A learning game for Python beginners. A program becomes a warehouse: every code line is a **station** on a board, and a **forklift** drives from station to station and runs the program step by step. Values are **stones**, variables are **sockets**, and lists, dictionaries and sets are **containers** with their own shapes.

The game exists in two forms:

- **Physical board:** 3D-printed parts (stations, road tiles, stones, trays, flags) that students lay out by hand on a pegboard.
- **Virtual board:** a single HTML file with a 3D version of the same board. It uses the same colours and shapes as the printed parts.

The game was made for the course *Orientierung: KI & Informationsmanagement* (Prof. Bartel, HNU, WS 25/26). It is also part of a scientific evaluation of how students experience the game.

Online version: https://pkostarev.github.io/Python-Board-Game/

---

## Why a warehouse?

Beginners often have no clear picture of what happens inside the computer while a program runs. Python-Lager gives them a concrete *notional machine* that they can see and touch:

| Python | In the warehouse |
|---|---|
| Code line | Station on the board |
| Running the program | The forklift drives the road, one station per step |
| Variable | Grey socket with a name label |
| Value | Stone; its colour shows the type (int blue, float dark green, str orange, bool yellow, None grey) |
| List / tuple | Tray with numbered compartments (a tuple has a sealed rail) |
| Dictionary | Box of drawers with name labels (keys) |
| Set | Round bowl, no duplicates |
| Reference | Dark blue address slip pointing to a container |
| Operator (`+`, `<`, `and` …) | White workbench, one per operator |
| `if` / loops | Blue / orange stations; the indented block lies one column to the right |
| `break`, `continue`, `return` | Red stations with flags that mark the jump |
| Function | A separate lane (workshop) that only runs when it is called |
| `print` / `input` | Label printer / terminal |

**Basic rule:** the shape says *what* a part is, the colour says *which one*.

---

## How to play

The virtual board has three modes (top of the screen):

1. **Introduction:** a short guided tour of the screen and the parts.
2. **Tasks:** 90 tasks in 7 sessions that follow the lecture slides:
   1. First steps
   2. Variables and data types
   3. Operators
   4. Decisions and functions
   5. Loops
   6. Data structures
   7. Strings and classes

   There are also missions for the physical board and "check the AI" tasks, where students test code that an AI claims is correct.

   Most tasks can be solved in three ways:
   - **View:** read the code, predict what happens, and step through it.
   - **Puzzle:** put mixed-up code parts in the right order.
   - **Write:** write the code yourself.

3. **Free building:** an empty board and a box of parts for your own programs.

Tips:

- **"Was ist was?" / "What is what?"** explains all parts.
- **Logbook** shows what changed in every step.
- **Shift report** at the end shows your predictions and your most frequent stumbling block.

---

## What the student sees while the program runs

- **One actor moves all values:** the forklift's gripper arm picks up a stone where it lies and puts it down where it belongs. A dotted light trail shows its path. Nothing moves on its own.
- **One highlight colour (amber)** marks what is happening right now; everything the step does not need fades into the background.
- **Workbench and blackboard:** expressions with several operators are calculated on a chain of workbenches, from the inside out. A blackboard shows the intermediate results.
- **Containers:** list indexes, dictionary drawers and nested access (`inventar["978-1"]["Titel"]`) light up compartment by compartment.
- **Function calls:** the forklift carries the arguments into the function's lane and brings the return value back.
- **Predictions:** before some steps, the student drags a stone onto the socket where they think it will land, and then sees whether they were right.
- **Errors in the warehouse:**
  - Endless loop: the forklift runs out of fuel.
  - IndexError: the forklift reaches into a compartment that does not exist.
  - TypeError: the workbench refuses two stones that do not fit together.
- **Blind flight:** values are hidden, like in an exam; they are revealed at the end.

---

## Educational basis

The design follows findings from research on multimedia learning and programming education:

- **Notional machines** (Sorva) and analogy through **structure mapping** (Gentner).
- **Boxes vs. labels for variables** (Hermans): containers are boxes, and names are labels or address slips. This makes aliasing visible.
- **Mayer's principles:** signalling, spatial contiguity, segmenting (one step at a time) and coherence (no extra animations).
- **Signalling and colour coding** (Ozcelik et al. 2009; Schneider/Richter meta-analysis): one highlight colour and few colour categories, because signalling helps learners with little prior knowledge the most.
- **Animation principles** (Tversky & Morrison 2002): animations must be easy to perceive and match the concept.
- **Engagement taxonomy** (Naps et al.): students predict, order and build, and don't only watch.
- **PRIMM** (Predict, Run, Investigate, Modify, Make) and **worked examples with fading:** View → Puzzle → Write.

---

## Running it

- Open `Python-Lager.html` in a current browser (Chrome, Edge, Firefox, Safari).
- **The first start needs internet**, because the 3D library (three.js) and the fonts are loaded from a CDN.
- If the 3D board cannot load, the editor, console and logbook still work.

**Language:** the game opens in German. The **EN / DE** button next to the title switches the language, and the choice is remembered. A link with `?lang=en` opens the English version directly. The Python code inside the tasks (variable names, texts) stays German in both versions, so that the automatic checks keep working.

---

## Technical overview

- **One self-contained HTML file.** It contains no build step and no server.
- **3D board:** three.js r147, with OrbitControls for the camera.
- **Own Python interpreter in JavaScript.** It covers a teaching subset of Python and runs step by step, so every step can be shown on the board. It also records every read and write to containers, which drives the animations.
- **Board planner:** turns code into the board layout (stations, columns for indentation, function lanes, flags, road tiles).
- **Parts list:** compares the parts a program needs with the printed set.
- **Saving and loading:** the board and the code can be saved and loaded.

**Testing:** automated browser tests (Playwright) run every task in every way (View, Puzzle, Write) in both languages. They check the results, step through all 90 tasks, and test the prediction stones.

---

## Evaluation

Students test the game at home with a short guide: the sheet "Hausaufgabe", about 30 minutes. Afterwards they fill in an **anonymous questionnaire** about their experience. The results will be used in a scientific paper on how a physical/virtual metaphor game supports Python learning, motivation and typical beginner difficulties.

---

## Limitations

- The game only supports a subset of Python, not the full language.
- The task code uses German names in both language versions.
- The board is designed for short teaching programs, not for large projects.
