# Christmas Feud

A survey-style party game for two teams, made for a church small-group Christmas party.

## Setting up: TV and phone
The game uses two screens. The TV shows only the game board, and the host runs everything from a phone.

1. **On the TV:** open the game link on a computer connected to the TV (or a smart TV's browser) and choose **This is the TV**. Click once to turn on sound and go full screen. Double-click the board any time to leave or re-enter full screen.
2. **On the host's phone:** open the same link and choose **This is the host's phone**. The bar at the top says **TV connected** when the two are linked.

The phone sees every answer. The TV only gets an answer when the host reveals it.

Both screens must be signed in to Claude as the game's owner (or an editor) for the phone to control the TV across devices. If you open `index.html` straight from this repository instead, the two views only connect when they're open in the same browser on one computer, for example the host view on a laptop and the board in a second window on the TV.

## How to play (host)
1. Type each group's name in the **Teams** section.
2. **Face-off:** read the question. One player from each group answers, and the better answer wins. Tap **Playing** for that group.
3. When a group gives an answer on the board, tap it in the list. It flips open on the TV and the points go into the bank.
4. For a wrong answer, tap **Wrong answer (X)**. A big X shows on the TV. After three, the other group gets one guess to steal. If they get it right, award the bank to them. If they miss, tap **Steal missed (X)** and award it to the playing group.
5. Tap **Award to …**, then **Reveal the rest** if you like, then **Next question**. The TV shows a "Round 2" screen.
6. Rounds 4–5 are double points and round 6 on is triple. You can change that under **Game settings**.

**Undo last step** fixes any mistake, and **−5/+5** adjusts a score. Under **Game settings** you can also hide the question from the TV, jump to any question, see the survey sources, edit questions, or start a new game (tap twice).

## Questions
The 14 built-in questions use real, published survey results. Every answer and point value comes from one of these polls:
- **YouGov** (December 2020, 1,200 US adults): favorite Christmas song, most disliked Christmas song, favorite Christmas movie
- **YouGov** (December 2025, about 1,100 US adults per survey): tree toppers, when trees go up and come down, finding out about Santa, kids' Santa traditions, holiday plans, holiday travel
- **Pew Research Center** (December 2013, 977 US adults, answers in their own words): what people most look forward to about Christmas, and what they like least
- **Lifeway Research** (2023, 1,004 Protestant pastors): Christmas events churches plan
- **Monmouth University Poll** (December 2023, 803 US adults): favorite Christmas cookie

On polls where people could pick several answers, the percentages were scaled so the board adds up to about 100. The game's **Survey sources** button lists every question with its poll, the original percentages and a link.

Click **Edit questions** to change them. Put each question on its own line, then one answer per line as `answer | points`, with a blank line between questions. A line starting with `Source:` appears under the question. Your edits are saved in that browser.
