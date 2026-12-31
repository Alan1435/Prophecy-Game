# Fulfill the Prophecy

A browser idle game about tending a sacred flame. Click to gather energy, or wait and let it build. The game rewards both ways of playing.

![A blue flame in a stone bowl, with energy at the top left and upgrades on the right](images/gameplay.png)

### [Play it in your browser](https://prophecy-game.vercel.app)

## How to play

1. **Click the flame** to gain Divine Energy. Clicking often builds up click power, which fades when you stop.
2. **Or wait.** Your passive gain grows the longer you leave the flame alone, and resets when you click.
3. **Buy upgrades** for four blessings: meditation, prayer, rituals and wisdom.
4. **Fulfill the prophecy** to choose a lasting bonus: patience, persistence or piety.

## How it's built

**TypeScript, PixiJS, Next.js, React and Tailwind CSS**

PixiJS draws the game, and Next.js serves the page. `ProphecyGame.ts` runs the main loop, and separate systems in `src/game/systems` handle upgrades, milestones, tooltips, bonuses and the flame animation.

## Run it

```bash
git clone https://github.com/Alan1435/Prophecy-Game.git
cd Prophecy-Game
npm install
npm run dev
```

Then open http://localhost:3000.

## Status

This is an early prototype. Progress isn't saved between sessions yet.
