# Christmas Feud

A survey-style party game for two teams, made for a church small-group Christmas party.

## Setting up: TV and phone
The game uses two screens. The TV shows only the game board, and the host runs everything from a phone. There are two ways to run it.

### Option A: GitHub Pages (no Claude needed)
One-time setup: in this repository on GitHub, go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, and click **Save**. After a minute or two the game is live at:

**https://kyle-b-frazier.github.io/family-fued---christmas-party/**

1. **On the TV:** open that link on the computer connected to the TV, choose **This is the TV**, and click **Start the board** to turn on sound and go full screen. The TV shows a 4-letter **game code** and a QR code.
2. **On the host's phone:** scan the QR code with the phone's camera. Or open the same link, choose **This is the host's phone**, and type the game code. The top bar turns green and says **TV … connected**.

The phone connects to the TV directly through the free [PeerJS](https://peerjs.com) service. Both devices need internet, but they don't need to be on the same Wi-Fi. The TV keeps its game code if the page is reloaded, and the phone reconnects on its own. The code also stays in the corner of the board in case you need to reconnect a phone mid-game.

### Option B: the Claude link
Open the game's Claude artifact link on both screens and choose **This is the TV** or **This is the host's phone**. Both screens need to be signed in to Claude with the game owner's account. No code is needed.

**On either option:** double-click the TV board to leave or re-enter full screen. The phone sees every answer, and the TV only gets an answer when the host reveals it.

## How to play (host)
1. Type each group's name in the **Teams** section.
2. **Face-off:** read the question. One player from each group answers, and the better answer wins. Tap **Playing** for that group.
3. When a group gives an answer on the board, tap it in the list. It flips open on the TV and the points go into the bank.
4. For a wrong answer, tap **Wrong answer (X)**. A big X shows on the TV. After three, the other group gets one guess to steal. If they get it right, award the bank to them. If they miss, tap **Steal missed (X)** and award it to the playing group.
5. Tap **Award to …**, then **Reveal the rest** if you like: it opens the remaining answers one at a time, a couple of seconds apart, so the room can shout guesses (tap **Stop revealing** to pause). Then tap **Next question**. The TV shows a "Round 2" screen.
6. Rounds 4–5 are double points and round 6 on is triple. You can change that under **Game settings**.

The **Undo** button under the answers takes back the last thing you did and says what that was, such as "Undo: revealed “Gingerbread”". Tap it again to go back further. Under **Game settings** you can also hide the question from the TV, jump to any question, edit questions, or start a new game (tap twice).

### Lightning round

When the main game ends (or whenever you like), tap **Start the lightning round** on the phone. One team sends up two players; the leading team is picked by default, and you can switch it.

1. Send Player 2 out of the room. Tap **Start timer** (20 seconds), read the 5 questions fast, and tap the answer Player 1 gives on each card. Tap **Not on the board** for a miss. Nothing shows on the TV yet.
2. Tap **Reveal Player 1's answers**. They open on the TV one at a time with a ding for each hit and a buzzer for a miss.
3. Switch to **Player 2** and bring them back in. Player 1's answers get covered on the TV. Player 2 gets 25 seconds. If they repeat one of Player 1's answers, tap it: the TV buzzes and they try again.
4. Tap **Reveal Player 2's answers**, then **Show the final result**. Reaching 200 points between them wins.

Undo works here too. **Back to the main game** returns to the regular board.

## Questions
The 50 built-in questions are picked to start arguments: Die Hard, real vs. fake trees, colored vs. white lights, trees before Thanksgiving, regifting, eating snow. They use real, published survey results from US polls. Every answer and point value comes from one of these:
- **YouGov** (2017–2026): Die Hard, what makes a Christmas movie, real vs. fake trees, colored vs. white lights, trees before Thanksgiving, naughty or nice, eating fresh snow, regifting, unwanted gifts, what "don't get me anything" means, ask or surprise, Secret Santa and White Elephant, saving wrapping paper, wrapping and gift-picking skills, how easy you are to shop for, washing new clothes, who cooks, whether the holidays start too early, staying up and kissing at midnight on New Year's Eve, favorite and most disliked Christmas songs, favorite Christmas movie, movies people have seen, favorite holiday drink, Christmas trees (when they go up and come down, toppers, how many), gift shopping progress, when presents get opened, Christmas music on the radio, gifts wanted, holiday party etiquette, gift etiquette, the holiday meal, New Year's resolutions, favorite day of the year
- **Monmouth University Poll** (2017, 2022 and 2023): favorite Christmas cookie, favorite carol, favorite animated TV special, holiday greetings, whether the season is enjoyable or stressful
- **Pew Research Center** (2013): what people look forward to and like least, family traditions growing up
- **Lifeway Research** (2023): church Christmas events churchgoers enjoy, churches' highest-attendance day
- **American Psychological Association / Harris Poll** (November 2023): holiday stress

On polls where people could pick several answers, the percentages were scaled so the board adds up to about 100. Sources aren't shown in the game. Each question's poll, link and original percentages are kept in `index.html`, in the `DEF` list.

Click **Edit questions** to change them. Put each question on its own line, then one answer per line as `answer | points`, with a blank line between questions. A line starting with `Source:` is kept as a note and isn't shown. Your edits are saved in that browser.
