# DSA Quest

Turn DSA practice into a game. Log every Accepted, earn XP, level up, keep your streak alive, and unlock topic "worlds" one by one, from Arrays all the way to Dynamic Programming.

A single `index.html` with no build step and no backend. Made mobile-first so you can grind problems from your phone.

<p>
  <img src="docs/home.png" width="300" alt="Home screen">
  &nbsp;
  <img src="docs/log-solve.png" width="300" alt="Log a solve">
</p>

## Features

- **XP & levels**: Easy 10, Medium 25, Hard 50. **×2 XP** if you solved it with no hints or editorial.
- **Ranks**: Novice → Apprentice → Code Squire → Algo Knight → Graph Ranger → DP Sorcerer → Grandmaster
- **Daily quest**: 1 Easy + 1 Medium in a day gives +30 XP bonus
- **Streaks**: current and best day streak
- **12 worlds**: Arrays & Strings, Hashing, Two Pointers, Sliding Window, Stack & Queue, Binary Search, Linked List, Trees, Heaps, Graphs, Backtracking, DP
  - Solve **8** in a world to unlock the next
  - Solve **10 including a Hard** (the boss) to clear it ⭐
- **12 achievements**: 7-day streak, 10 no-hint solves, 5 Hards, all worlds cleared, and more
- **Recent runs** log, with tap-twice delete

## Use it

1. Open `index.html` in any browser, or host it on GitHub Pages.
2. On iPhone: Safari → Share → **Add to Home Screen** and it opens like an app.
3. Progress is saved in your browser's `localStorage`. It stays on that device and browser only.

## Customize

Everything lives at the top of the `<script>` block:

```js
const WORLDS = [...];            // topics & order
const UNLOCK = 8, CLEAR = 10;    // world unlock / clear thresholds
const XP = {E:10, M:25, H:50};   // points per difficulty
const RANKS = [...];             // level → title
```

Colors are CSS variables in `:root`.

## Tips for making it stick

- Short daily sessions (1 Easy + 1 Medium) beat long weekend grinds.
- Be honest with the 🧠 no-hint toggle. It's the main signal you're actually improving.
- Re-solve old problems against the clock to build speed.

## License

MIT
