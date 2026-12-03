# Devengers Jakenpoi
A mobile-friendly Filipino rock-paper-scissors game based on the [original Devengers Netlify Drop demo](https://devengers-jakenpoi.netlify.app/) published April 5, 2023.

[Play the portfolio edition](https://rovm.netlify.app/games/jakenpoi/)

## Play
Pick Bato (rock), Papel (paper), or Gunting (scissors) using touch, a mouse, or keys 1–3. The computer chooses independently each round. A win earns one point and a draw earns none. The first side to three wins the match. Bagong laban resets both scores.

## Run and deploy
From the repository root run `python3 -m http.server 8000` and open `http://localhost:8000/games/jakenpoi/`. The game has no dependencies or build step. The portfolio's existing Netlify deployment publishes it at the same relative path.

## Files
- index.html contains the scoreboard, controls and live round announcements.
- style.css controls the responsive layout and focus indicators.
- game.js handles draws, scoring, keyboard input, match completion and restarting.
