# Delta Force Poker Collection Tracker

[中文](./README.md)

A single-page web tool for tracking poker card collection progress in *Delta Force*. Open `poker-collection-app.html` to manage a 54-card set, including 52 standard cards and two jokers.

## Features

- Filter by status: all, collected, missing
- Filter by suit: spades, hearts, clubs, diamonds, jokers
- Search by rank, suit, or `JOKER`
- Shows collected count, remaining count, and completion progress
- Keeps recent collection history in the current browser
- No login, backend, or dependencies required

## Usage

Open this file directly in a browser:

```text
poker-collection-app.html
```

Click a card and confirm to add it to or remove it from the collection. Data is stored in browser `localStorage`, so switching browsers, clearing site data, or using private browsing may lose the saved progress.
