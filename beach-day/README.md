# Beach Day

A calm lemonade-sorting game at the beach. Jars hold layers of lemonade flavors; pour from one jar to another until every jar is a single flavor. The scene is painted art made in Adobe Firefly (`art/`); jars and lemonade are drawn in code.

Play at https://radr500-dot.github.io/Games/beach-day/ (on iPhone: Safari → Share → Add to Home Screen).

## How to play

- Each jar holds four layers. Tap a jar to pick it up, then tap another to pour its top layer in.
- Lemonade can go into an empty jar or onto the same flavor, if there's room. Matching layers on top pour together.
- No timer and no way to lose: unlimited **Undo**, **Restart**, and a **Spare** empty jar once per level.
- **Hint** suggests a good next pour and explains why in words. If the mix gets tangled beyond rescue, the hint offers to take you back to the last point that can still be finished.
- Light look "Shoreline", dark look "Moonlit Bay", or match the phone (Settings).
- On a computer: number keys 1 to 9 pick bottles, Ctrl/⌘+Z undoes, H gives a hint.

## How it works

- `engine.js`: the pouring rules, a seeded level maker (level N is always the same puzzle) and a depth-first solver. Every level is checked by the solver before it's shown, so it can always be solved. Hints come from the same solver.
- `app.js`: screens, drawing, saving progress (localStorage, `bd-` keys).
- Levels grow from 3 colors to 7. Endless.
- `sw.js` keeps an offline copy (cache `beach-day-vN`).
