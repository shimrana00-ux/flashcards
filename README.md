# Spaced Repetition Flashcards

Flashcards that schedule themselves. Answer a card correctly and it comes back in a few days, then a week, then a month. Miss it and it returns tomorrow. A few minutes a day beats cramming the night before.

**Play:** https://shimrana00-ux.github.io/flashcards/

![Spaced Repetition Flashcards demo](demo.svg)

## What it does

- Study queue built from cards that are actually due, with a progress bar for the session
- Click (or press Space) to flip a card, then grade yourself honestly: "Still learning" or "I know this"
- Simple spaced intervals — 1, 3, 7, 14, 30, then 60 days — as a card levels up
- Multiple decks (the starter set has Finance, Spanish, and General), filterable per session
- Stats for cards total, due now, well learned, and lifetime accuracy
- Add and delete cards, shuffle the queue, or untick "Due cards only" to practise everything
- Keyboard friendly: Space to flip, 1 for still learning, 2 for know it
- JSON export/import so your deck and progress can move with you

Cards and progress are stored in your browser's localStorage.

## Run it locally

Open `index.html` in any browser. No build step, no dependencies.

## Built with

Plain HTML, CSS, and JavaScript in a single file.

Built by Shimran Alam.
