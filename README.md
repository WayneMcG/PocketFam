# Pocket Familiars

Texas Hold'em with classes, familiars and items that bend the rules. Burn a board card, redraw your hand, climb a ladder to a better hand. Last one holding chips wins.

**Play:** https://waynemcg.github.io/PocketFam/

## Playing with friends

1. The host opens the page, scrolls to **Host a table for friends** and clicks **Host a table**.
2. The host presses **Copy invite link** and pastes it in the group chat. (Or just reads out the four-letter code.)
3. Everyone else opens the link, types their name and presses **Join table**. Without the link: open the page, type your name and the code in the box at the top, press **Join table**.
4. The host can add bots to fill empty seats, then presses **Start game**.

The host's browser runs the game, so the host keeps the tab open. If someone drops out or refreshes, their seat sits out hands (keeping chips, familiars and items) until they rejoin with the same code. Browsers connect directly to each other (via PeerJS); hole cards are encrypted per player, so nobody can read another player's hand from the network traffic.

Home Wi-Fi and mobile data work best. Some work or school networks block direct browser connections; switching to mobile data usually fixes it.

## Voice chat

Once the game starts, press **Join voice** at the top of the table and allow the microphone. Everyone who joins hears everyone else, so there is no need for a separate Discord call. A green ring shows who is talking; **Mute** and **Leave voice** sit next to it. Audio goes directly between browsers, the same way the game does. Headphones stop your speakers echoing into your mic.

## Profiles

Your name, photo, favourite class and stats (games, wins, pots won, biggest pot, best hand) are saved in your browser on that device. No account or password. Tap the photo circle on the start screen to add or change a picture; everyone at the table sees it on your seat.

## Solo

Pick **Play against bots** for a table on one device. Bots have personalities (Rock, Shark, Maniac, Calling Station, Trickster) and use their classes and items.

## What's in the box

- 6 classes, each with an ability: Cardsharp, Seer, Saboteur, Alchemist, Thief, Banker
- 8 familiars that evolve after 3 and 6 pot wins
- 7 items bought at the market every third hand
- One boost per hand, and only on a pair or better

Everything is a single self-contained `index.html`, no build step needed.
