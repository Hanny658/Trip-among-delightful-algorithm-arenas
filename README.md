# Trip Among Delightful Algorithm Arenas

On the way to an algorithms lecture, a CIS student lands in a town where the
locals speak C. Even the slime in the West Forest has questions about pointers.

## Play in RPG Maker MV

Open [Game.rpgproject](Game.rpgproject) in RPG Maker MV (project version 1.6.1),
start a playtest, and select **New Game**. The prologue offers two routes.

- **Experience the whole story (Under Construction)** takes you through the
  university and into town. Register at the guild, accept the first quest,
  and head to the West Forest. The current story ends at the capital.
- **Proceed to End-boss Battle** takes you directly to Shaanan. Speak to him
  to start a nine-question quiz on algorithms and C.

Use the arrow keys to move, Enter to interact or confirm, and Esc to cancel
or open the menu. Playtest saves stay in the local `save/` directory.

## Editing the quizzes

The questions and scoring are RPG Maker map events. Open **West Forest**
(`data/Map008.json`) for the slime encounter or **Endboss-Shaanan Cohley**
(`data/Map011.json`) for the final quiz. The corresponding question images
in `img/pictures/` use the prefixes `[fq]` and `[eb]`.
