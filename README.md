# Ghost Matinee

A 3D haunted movie theater you can visit with friends as ghosts. Anyone in the room can load a movie (or share their screen) and it streams to everyone, with synced play/pause/seek, shared subtitles, chat bubbles, and a lobby with a concession stand.

Play it here: https://michael-hauffe.github.io/Theatre/

## Known good versions

Each confirmed version is saved as its own branch. Leave those branches alone; new work goes on `main`. If a later change breaks something, the code can be restored from the branch.

### v2.0, confirmed working on November 1, 2026 (latest)

Saved as the branch [`v2.0-working`](https://github.com/Michael-Hauffe/Theatre/tree/v2.0-working). Everything in v1.0, plus:

- **One projector for the room.** Anyone can press Load movie or Share screen. Everyone else's Load movie turns gray, and the person showing gets Stop movie, which clears it for everyone. The room host's browser referees who gets the projector.
- **Fresh start between showings.** Whenever the projector is freed (Stop movie, Stop sharing, `/admin reset movie`, or the projectionist leaving), every computer discards the old picture and sound connections and sets them up from scratch.
- **Self-repair.** If a screen share or playing movie shows no picture for 8 seconds, or a playing movie freezes for 8 seconds, that computer reconnects to the projectionist by itself (up to 3 tries in a row, then it shows a notice).
- **Eating in first person.** Your snack shows in your hand and comes to your mouth with each bite or sip.
- **Throwing food.** Hold Throw (or T) to charge: a tap is a gentle toss, 2 seconds is a hard throw, 6 seconds is full power. Food bounces off walls, seats, counters and ghosts, everyone sees it, and it disappears after 30 seconds.
- **Mortimer**, the concession ghost behind the counter. Talk to him with the button, R, or by clicking him.
- **Lobby posters**: 20 original ghost movies as JPG files, six shown at a time, picked randomly per room, with numbered frames. Add, remove or replace them like any image (below).
- **Admin commands** typed in chat, for everyone in the room (below).
- **Show Shortcuts** button that shows the shortcut list only while held.
- **Debug screen**: hold the ` key to see live details on the room, the projector, picture and sound, snacks and performance. Press **P** to copy it all so you can paste it into a message. On the welcome screen, **P** or the **Copy connection details** link copies it too, including a "Last join attempt" section that shows step by step how far a failed join got (joining waits 30 seconds before giving up). A "Routes" section shows, for the room link and each video link, which kinds of network address each computer offered, how many routes were tried and which one is in use, which shows why chat can work while video doesn't. Both also count how many network addresses each computer sent and received, which shows when the other computer's addresses never arrived.

If the picture or sound doesn't reach someone, have them hold ` and press P, then paste what was copied. The "Receiving" section shows whether their computer is connected to the projector and how many frames have arrived.

### v1.0, confirmed working on November 1, 2026

Saved as the branch [`v1.0-working`](https://github.com/Michael-Hauffe/Theatre/tree/v1.0-working) (commit `96160b4`):

- Hosting and joining rooms with a 5-letter code or invite link
- Host-only movie file, streamed to guests with picture and sound
- Synced play, pause and seeking for everyone
- Host's subtitles (.srt, .vtt, .ass) shared with all guests
- Host screen sharing onto the theater screen
- High-quality stereo audio for guests
- Hallways, lobby and concession stand, including the employee area behind the counter
- Buying, holding, eating and drinking snacks with Ghost Bucks
- Hide HUD button

## New since v2.0 (not yet confirmed)

- **Skip buttons:** −10s and +10s next to Play (or J and L) skip the movie for everyone. Grayed out during a screen share.
- **Full view:** press **M** to watch just the movie, filling the whole screen like a normal video player (with subtitles). Press **M** or **Esc** to go back to the theater. The controls fade after 3 seconds without moving the mouse.
- **Pick up thrown food:** float next to it and press **X**, the Pick up button, or click it. It goes back in your hands with the bites it had left, and disappears for everyone.
- **More from Mortimer:** about 20 new everyday lines and reactions to being hit with food. Now and then (about 1 talk in 10) he lets slip something about his past; those lines are in their own list, `NPC_BACKSTORY`, in `index.html`.
- **Sharper picture for bigger groups:** whoever shows the movie uploads a separate copy to each viewer, so with several people the bandwidth runs thin. Each viewer's copy now drops to a smaller picture size (1080, 720, 540 or 360 lines) when its bandwidth can't keep the full size sharp, and steps back up when it can. The debug screen shows each viewer's bandwidth, picture size and what's limiting it.
- **Invisible ghosts:** Hide HUD (or H) also hides names and chat bubbles, fades every ghost (you and Mortimer included) out completely, and hides snacks held in hands, so nobody blocks the movie. Thrown snacks stay fully visible.
- **Lobby TVs:** two TVs high on the back wall, either side of the concession counter, show whatever is on the big screen (with subtitles), so you can keep watching while you get snacks.
- **Relay servers for tough networks:** if two players' connections can't link up directly (the black screen with the connection stuck on "checking", or two computers on the same home network), the video and voice go through a relay instead. The relay is ExpressTURN's free plan (1 TB a month, no card on the account, so it can't cost anything; if the allowance ever runs out it just stops until next month and the game works as it did without it). Its login is in `EXPRESSTURN` in `index.html`. The old free relays (Open Relay, PeerJS) shut down in November 2026 and were removed. The debug screen's "Relay check" shows whether the relay is reachable from your computer. The version from just before this change is saved on the `v2.44-before-cloudflare` branch.
- **The room survives the host leaving:** the next person in line (in the order people joined) becomes the host automatically and everyone reconnects to them. A movie shown by anyone other than the old host keeps playing.
- **Reconnecting after a dropout:** if your connection to the room blips, the game shows "Reconnecting…" and gets you back in for up to 90 seconds, keeping your ghost, money and snacks. If the person showing the movie drops out, the projector waits 10 seconds for them before freeing up.
- **Passing the picture along:** whoever shows the movie sends it straight to at most 3 viewers; each of them passes it on to up to 2 more. This lets bigger groups watch without overloading one person's upload. Change the number with `/admin direct viewers 3`.
- **Personal subtitle size:** the Subs: M button (or - and =) changes subtitle size just for you, and it's remembered. Hide subs was already just for you.
- **Emotes:** press 1 to 5 and your ghost screams, laughs, cries, claps or shushes, for everyone to see (no speech bubble).
- **Mortimer remembers you:** he greets returning players by name, notices how long it's been, knows your usual snack, counts repeat orders and remembers who throws food at him. The memory lives in your browser.
- **Rotten tomatoes:** a new item at the concession stand ($2.25). It works like any other snack, but if you throw it at the movie screen it splats there (in full view too), slides down a bit, and fades away after about 20 seconds. `/admin clear food` wipes splats off too. Hit another player with a rotten tomato (or cranberry sauce at Thanksgiving) and it splats on their face instead: a big splat instantly covers part of their view for about 4 seconds, then slides down and fades over the next 6, and everyone else sees the splat on that player's face.
- **Margaritas:** $6 at the concession stand, 3 sips each. One drink does nothing; two and your movement drifts; three and your vision blurs; four and you black out and wake up at the counter to Mortimer scolding you. Mortimer has lines for each stage, comments on every margarita you order, scolds you harder each time you black out, and remembers blackouts from earlier visits. Your body processes it (starting 30 seconds after your last sip, about one drink every 2 minutes), so every effect wears off. Water helps a little.
- **Pictures come back after a connection drops:** if someone's internet chokes (a game or big download hogging it) and the connection to the person showing the movie or screen dies, both sides now notice and reconnect on their own within about 10–30 seconds. Before, the picture stayed frozen until the showing restarted.
- **Halloween showing** (the first choice in the **Holiday** dropdown, and the default): the original haunted theater, where everyone's a ghost. Mortimer has Halloween remarks.
- **Thanksgiving showing:** pick Thanksgiving from the **Holiday** dropdown on the welcome screen before hosting (or before looking around alone). Everyone in the room becomes a turkey (every other tail feather in your bedsheet color, and they flap their wings while flying), the theater and lobby get pumpkins, corn bundles, leaf garlands, falling leaves and warm autumn light, the screen's title card says "Gobble Matinee", and Boo becomes "Gobble!". Guests get the host's choice automatically. Mortimer stays a ghost, but wears a pilgrim hat and has holiday remarks. Ordering a turkey leg sends Mortimer flying off to steal one from a random player (their turkey loses a leg) and bring it back to you. The concession stand adds Thanksgiving foods: turkey leg, pumpkin pie, potatoes & gravy, cranberry sauce (which splats on the screen like a rotten tomato when thrown) and hot apple cider.
- **Christmas showing:** everyone is a slim four-legged reindeer (with a scarf in your bedsheet color and a little bell, so Boo becomes "Jingle!"); reindeer still fly, and their legs move as they walk. Mortimer plays Santa (hat, beard, red coat and belt), sitting in a big red-and-gold Santa chair beside the lobby's Christmas tree. To order, go to the chair (**Visit Santa**, or O): you sit on his lap, the order menu becomes a letter to Santa ("For Christmas, I would like…"), and **everything you ask for is free**. Closing the menu puts you back where you were. The counter just points you to Santa. Decorated trees by the screen and in the lobby, twinkling string lights, wreaths, falling snow. Christmas foods: hot cocoa, candy cane, gingerbread man, eggnog, Christmas cookies. **Gary** stands in the back-right corner of the lobby: a scruffy, slightly-too-small reindeer with one antler that grew in sideways and a baggy hand-knitted green sweater. Say something mean near him (or with "Gary" in it) and he answers with a hurt little comeback; say something nice and he cheers up. Throw food at him and he flinches, the food sticks to his sweater for about 25 seconds, and he says something pitiful. Press **R** next to him (or click him) to talk to him, just like Mortimer: he introduces himself, then tells you little stories about his life, or mentions what's going on (food on his sweater, the snack in your hand, and whether you're one of the people who picked on him). He remembers who keeps picking on him and calls them out by name, droops when he's had a rough time, and Mortimer (as Santa) sometimes chimes in to defend him or to join in.
- **Easter showing:** everyone is a four-legged bunny in their own color (snacks are carried in the mouth). Bunnies can't fly: they hop along the floor like real rabbits (the hind legs kick back to push off, the front paws reach out to land), and Space (or E) jumps. Mortimer wears bunny ears. Pastel eggs hidden all over the building, tulips, pastel bunting, a "Happy Easter" banner, drifting petals. Easter foods: carrots, chocolate bunny, jelly beans, hot cross bun, marshmallow chicks.
- **Independence Day showing:** everyone is a person (shirt in your bedsheet color). People can't fly: they walk, and Space (or E) jumps. **Every bite of food adds 14 lbs** (everyone starts at 180), up to 800 lbs, and your person gets visibly wider with a big belly; **walking burns it off** at 1 lb for every 3 feet walked. Everyone sees your weight. The concession stand sells **fireworks**: press F to light one (it shoots up and bursts) or T to throw it (it bursts where it lands, about 1.4 seconds after leaving your hand). A burst within about 2.4 m of a player blows off a limb for the rest of the showing (left arm, right arm, left leg, right leg); down to one leg, you hop around on it; lose all four and you're a ghost. Everyone sees missing limbs. Mortimer wears the American flag as a cape and a stars-and-stripes top hat. The theming is deliberately excessive: flags on every wall and across the theater ceiling, two rows of bunting, flags on poles by the stage and hanging in the lobby, "Land of the Free", "Home of the Brave", "Liberty" and "Freedom" banners with eagles, a "U·S·A!" banner on the counter, falling stars, fireworks going off overhead, and room light that cycles red, white and blue. Boo becomes "USA! USA! USA!". Foods: freedom fries, apple pie, red-white-and-blue ice pop, liberty burger.
- **New Year's Day showing:** the same people and fireworks rules as Independence Day, without the American theming: "Happy New Year" banners with the coming year, gold, silver and black balloons, confetti, gold and silver fireworks overhead, and a few things still up from Christmas (lobby string lights, a little tree, a sign promising to take it down). Mortimer wears a party hat. Foods: fireworks, champagne (counts toward drinks like a margarita), black-eyed peas for luck, leftover Christmas cookies. Boo becomes "Happy New Year!".
- **Adding a holiday:** add it to `HOLIDAYS` and `HOLIDAY_DEFS` in `index.html` (see "More holidays" in the script).
- **Push-to-talk voice chat:** in a room, hold **Z** (or hold the **Hold to talk** button next to Boo!) and everyone in the room hears your voice; let go and you're silent again. Or click the **Mic** button (or press **N**) to leave your microphone on: everyone hears you all the time until you click it (or press N) again. The open mic stays on when you switch windows, is off every time you join, and turns off when you leave the room. A speaker icon appears next to a name in "In the house" while that person's voice is actually coming through. The **Voice** button opens Voice settings: a **mic sensitivity** slider (0–100%, with a live meter of your microphone and a line showing where sound starts being sent; 100% sends everything, lower keeps out background noise, 0% sends nothing) and a **volume for each person** (0–200%, only in your own ears). Both are remembered on your computer; volumes are remembered by the person's name. The first press asks to use your microphone; after that it stays connected while you're in the room (the browser shows it as in use), but only sends sound while you hold the button. A microphone appears on your name tag and your line in "In the house" while you talk. Each person's voice goes straight to each of the others. Headphones help keep the movie's sound out of your microphone. The debug screen has a "Voice chat" section, and Routes lists each voice connection.
- **Update check:** if your browser is showing an old saved copy of the game, a bar offers a Refresh.

## Admin commands

Anyone in the room can type these in the chat box. Commands that change things are carried out by the host's browser for everyone; a guest's command works just the same.

| Type this | What it does |
|---|---|
| `/admin show commands` | Shows this list on your screen |
| `/admin list posters` | Numbers of the six poster frames (also on brass plaques under each frame) and of every poster image |
| `/admin set poster 2 to image 3` | Puts image 3 in frame 2, for everyone |
| `/admin reset poster 2` | Frame 2 goes back to its random pick |
| `/admin shuffle posters` | A new random set of posters |
| `/admin reset posters` | Back to the room's original posters |
| `/admin reset movie` | Stops the movie or screen share; Load movie works again for everyone |
| `/admin pause` | Pauses the movie for everyone |
| `/admin clear food` | Removes all thrown food and splats on the screen (tomato, cranberry), including any on your own view |
| `/admin announce Showtime!` | A big message across everyone's screen |
| `/admin mortimer Welcome, folks!` | Mortimer says it |
| `/admin list people` | Who's in the room |
| `/admin kick Ben` | Removes someone (they can rejoin with the code). The host can't be kicked |
| `/admin summon` | Brings everyone to where you are |
| `/admin give everyone 20` | Gives everyone 1 to 100 Ghost Bucks |
| `/admin direct viewers 3` | How many viewers get the movie straight from whoever shows it (1 to 10); everyone else gets it passed along by another viewer |

## Lobby posters

Every poster is an ordinary image file in the [`posters`](posters) folder, listed in [`posters/posters.json`](posters/posters.json). The 20 ghost-movie posters that come with the game are JPGs there too, so you can open, edit or replace any of them in an image editor. Each room shows six of them, picked at random (everyone in the same room sees the same six), and only those six are downloaded.

**To add your own poster:**

1. Put the image in the `posters` folder. JPG, PNG, WebP or GIF all work. Portrait images shaped like a movie poster (2:3, for example 600×900 pixels) look best; other shapes get their edges trimmed to fit the frame.
2. Add its file name to the `images` list in `posters/posters.json`, in quotes, with a comma after the line before it:

   ```json
   {
     "images": [
       "the-last-matinee.jpg",
       "...the other built-in posters...",
       "my-poster.jpg"
     ]
   }
   ```

3. Commit the changes. GitHub Pages updates the site within a minute or two.

**To remove a poster** from the rotation, delete its line from the list (you can leave the file in the folder). **To replace one**, save your image over the old file with the same name.

The order of the list sets the image numbers used by `/admin set poster 2 to image 3`. The file name becomes the poster's name in `/admin list posters` (`my-poster.jpg` shows as "My Poster"). File names are case-sensitive and must be directly in the `posters` folder, not a subfolder. If a listed file is missing, its frame shows a "Coming soon" card.

**Making more ghost posters in the same style:** open [`tools/poster-maker.html`](https://michael-hauffe.github.io/Theatre/tools/poster-maker.html). It draws the 20 built-in posters with code and has a download link under each. To change a title, tagline or colors, edit the `GHOST_POSTERS` list in that file.

## Hosting tips

- Load movies and share screens from Chrome or Edge. Everyone else can watch in any browser.
- The upload speed of whoever loads the movie limits how many friends get smooth video. Three or four is comfortable on typical home internet.
- To share sound during a screen share, tick "Share system audio" (Windows) or share a single Chrome tab (Mac).
- The room host's browser keeps the room together. If the host leaves, the next person in line takes over as host automatically.

## For developers

See [CLAUDE.md](CLAUDE.md) for house rules (including: comment all code heavily) and how the code is organized. The whole game is in `index.html`, with an overview at the top of the file.
