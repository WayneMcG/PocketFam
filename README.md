# Pocket Familiars

Texas Hold'em with classes, familiars and items that bend the rules. Burn a board card, redraw your hand, climb a ladder to a better hand. Last one holding chips wins.

**Play:** https://waynemcg.github.io/PocketFam/

## Playing with friends

1. The host opens the page on a laptop, picks a class and clicks **Host a table**.
2. Everyone else opens the same link, enters the four-letter table code and joins.
3. The host can add bots to fill empty seats, then presses **Start game**.

The host's browser runs the game, so the host keeps the tab open. If someone drops out, a bot plays their seat until they rejoin with the same code. Browsers connect directly to each other (via PeerJS); hole cards are encrypted per player, so nobody can read another player's hand from the network traffic.

Home Wi-Fi and mobile data work best. Some work or school networks block direct browser connections; switching to mobile data usually fixes it.

## Solo

Pick **Play against bots** for a table on one device. Bots have personalities (Rock, Shark, Maniac, Calling Station, Trickster) and use their classes and items.

## What's in the box

- 6 classes, each with an ability: Cardsharp, Seer, Saboteur, Alchemist, Thief, Banker
- 8 familiars that evolve after 3 and 6 pot wins
- 7 items bought at the market every third hand
- One boost per hand, and only on a pair or better

Everything is a single self-contained `index.html`, no build step needed.
