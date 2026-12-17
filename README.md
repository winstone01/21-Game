# Winstone’s 21

A browser-based blackjack-style card game built with HTML, CSS and vanilla JavaScript. Draw cards and try to finish closer to 21 than the dealer without going over.

[Play Winstone’s 21](https://winstone01.github.io/21-Game/)

## How to play

1. You start with two cards. One of the dealer’s cards is face down.
2. Choose **Hit** to draw another card or **Stay** to finish your turn and reveal the dealer’s hidden card.
3. Going over 21 is a bust. If you stay within 21, you win when the dealer busts or your total is higher. Equal totals within 21 are a tie.
4. Refresh the page to deal a new round.

## What I built

- A shuffled 52-card deck with four suits and card images.
- Hand scoring with face cards worth 10 and aces counting as 11 or 1.
- Hit and Stay controls that update the cards and display the round result.

## Run locally

Clone or download the [repository](https://github.com/winstone01/21-Game), then open `index.html` in your browser or serve the folder with VS Code Live Server. Keep the `cards/` folder alongside the HTML file.
