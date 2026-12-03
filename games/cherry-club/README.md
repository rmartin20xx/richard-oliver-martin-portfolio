# Cherry Club
A three-reel, single-payline slot machine built in HTML, CSS and vanilla JavaScript. [Play on Netlify](https://rovm.netlify.app/games/cherry-club/) or open Games in the [portfolio](https://rovm.netlify.app/#projects).

## Play
Start with 500 virtual credits. Select a bet of 1, 5, 10, 25 or 50 using the minus and plus buttons, then press Spin. Three identical symbols on the center line win. The multiplier applies to the full bet. A 10-credit bet on three cherries pays 120, for a net gain of 110. All other lines pay zero.

| Three matching symbols | Multiplier |
| --- | ---: |
| Lemon | 8× |
| Cherries | 12× |
| Bell | 16× |
| Bar | 24× |
| Lucky seven | 50× |

Each reel picks independently from five equally weighted symbols for each round. The upper and lower partial rows are decorative. At zero balance, use Refill credits for another 500. Credits are for play only and have no monetary value.

## Run locally
From the portfolio repository root, run `python3 -m http.server 8000` and open `http://localhost:8000/games/cherry-club/`. No packages, API keys or build commands are required.

## Implementation and deployment
- `index.html` contains the cabinet, controls, live result announcement and paytable dialog.
- `style.css` draws the marquee, illuminated trim, cylindrical reel shading and raised control deck.
- `game.js` handles independent draws, staggered reel stops, optional synthesized audio and credit settlement. Settlement is saved before animation so refreshing during the reveal preserves the result. Storage is local to the browser, and play continues in memory when storage is unavailable.
- Native buttons support touch and keyboard activation. Reduced-motion preferences skip the reel animation.
- The game ships in the portfolio's existing static Netlify deployment. Its card is registered in the root index.html project list.
