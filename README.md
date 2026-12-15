# 2-7 Triple Draw Simulator

A Monte Carlo simulator for No-Limit 2-7 Triple Draw that I built to study
pat-vs-break spots. You give it a starting five-card hand and it runs thousands
of trials drawing from a randomly shuffled deck, then shows you what your hand
actually turns into and whether standing pat or breaking is the better play.

If you don't play 2-7: it's a lowball game where the best possible hand is
7-5-4-3-2. Aces are always high, and straights and flushes count against you,
so you're trying to make the lowest five unpaired cards you can.

## Running it

Requires Node.js 18 or newer (Vite 5's minimum supported version).

```
npm install
npm run dev
```

Then open the local URL it prints, usually http://localhost:5173.

To build a production bundle instead, use `npm run build` (output goes to
`dist/`), and preview it locally with `npm run preview`.

## What it does

- Type in a hand like `9s 6h 4d 3c 2s` (use `T` for ten, e.g. `Ts`, not `10s`; letters are case-insensitive) or hit "Deal random"
- Runs 30,000 trials by default (adjustable in the UI, minimum 1,000), playing out three draw rounds like a real hand
- Shows the final hand distribution bucketed from best (7-low) to worst
  (Pair+, which lumps together every non-qualifying hand: pairs, two pair,
  trips, straights, flushes, full houses, quads, and straight flushes)
- Pat-vs-break panel that compares keeping your made hand versus breaking the
  top card to draw one, and tells you how often breaking ends up better, tied,
  or worse

The point is to put an actual number on a decision that's usually just feel. If
you've got a rough made 9, is it worth breaking to a smoother draw? Run it and
see.

## How the sim works

Standing pat is deterministic (no cards change, so it's scored once). Breaking
is simulated: for each trial it deals a replacement off the remaining deck,
then plays out up to two more draws using a simple heuristic that keeps the
lowest unpaired cards, stopping early if that heuristic hand is already pat.
After the draws finish it scores the final hand with a 2-7 evaluator where
lower is better and straights and flushes get pushed down the rankings.

## Known limitation

The auto-draw heuristic keeps low unpaired cards but it doesn't actively avoid
drawing into straights or flushes (it never looks at suits), so the numbers
are a little rougher than a real solver.
Fixing that means writing proper 2-7 draw logic, which is the next thing I'd
add.

## Built with

- React 18
- Vite
- Plain JavaScript, no other dependencies

## Author

Neel Ramachandran
