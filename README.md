# Liberté City

*Paris, July 10–14, 1789 — a street-level simulation of the storming of the Bastille.*

A low-poly, third-person open-world game in a single HTML file. You play **Jean-Baptiste Moreau**, a 26-year-old journeyman joiner from the Faubourg Saint-Antoine who has to bring home a four-pound loaf of bread every night while Paris slides into revolution around him.

It is meant to be played **at home, at the student's own pace**, not in a class period: there is a lot to explore, and a full playthrough of the five days takes several hours.

## Running it

- **Online:** open `index.html` from GitHub Pages (Settings → Pages → deploy from this branch), or any static web host.
- **Offline file:** double-click `index.html`. The 3D library (Three.js r128) is loaded from `cdnjs.cloudflare.com`, so the computer needs an internet connection the first time it opens the game. Everything else (the city, characters, sound) is generated in code; there are no other files.
- Works in current Chrome, Edge, Firefox and Safari, on Chromebooks, tablets and phones. Graphics quality adjusts itself to keep the frame rate up (see below).

## If it runs slowly

Out of the box (**Graphics: Auto**) the game watches its own frame rate and steps down in this order:

1. Below 50 frames a second it swaps its sharp shadows for softer ones.
2. Below 42 it lowers the resolution.
3. Below 30 it turns the shadows off.

When the computer catches up, it puts them back.

- **Pause → Graphics** cycles through three levels, and the choice is remembered on that computer:
  - **Auto**, as above;
  - **High**, with sharp shadows always on;
  - **Low**, which removes the shadows, wall and roof texture, window frames, the reflections in glass, wet gutters and the river (and the glints on it), the mist on the river, the mud and puddles in the streets, the wear on the lawns, the streaks of weather on the walls, the colour grade, cloud shadows and chimney smoke, caps resolution at ¾, and puts a quarter fewer people in the street.
- **Press `F`** (or Pause → Performance readout) for a live line in the corner showing:
  - frames per second;
  - the graphics level and resolution;
  - the shadows (2048 = sharp, 1024 = soft, or off);
  - draw calls and triangles;
  - how many people are being drawn.

  About 30 fps or more plays smoothly. If a Chromebook stays under 20, switch to Low.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Walk / run | `W A S D` or arrows, hold `Shift` to run | Left stick (push to the edge to run) |
| Talk, buy, enter, take a job | `E` or `Enter` | **ACT** |
| Strike, smash, fire | `Space` | **STRIKE** |
| Rally people to you | `Q` | **RALLY** |
| Pocket map and ledger (tap a place to make it your target) | `M` or `Tab` | **MAP** |
| Look around | Drag with the mouse, wheel to zoom | Drag on the picture |
| Pause | `P` or `Esc` | **II** button |
| Performance readout | `F` | Pause → Performance readout |

## How it plays

The game opens with a short card of controls and the one rule that matters (bread every night). Aura and Heat are explained in a one-line tip the first time each comes up; the full guide is under Pause → How to play.

- **Finding the way.** A small chevron at your feet points along the streets toward your objective (gold), or toward a place you picked from the pocket map (blue). The beacon follows your pick, and it is let go when you arrive. The objective folds down to its label after a few seconds, and is shown again the first time you step outside each day; hover over it or tap it to read it at any time.

- **Home.** Every day begins in the attic, four flights up on the rue de Charonne, with your mother Marguerite and your sister Lucie: the near wall is cut away so the whole room is in view, and the gold chevron points to the door down to the street. Bring the bread back up and put it on the table, and the family sits down to supper and the day ends. You can come and go as you like before that, talk to your mother or sit an hour with her, or go to bed hungry. Wherever they appear, in the talk panel or on a name plate, they are labeled *Marguerite, your mother* and *Lucie, your sister*, and the family share one color: the madder red of Jean-Baptiste's cap and neckerchief is his mother's shawl and his sister's neckerchief and cap ribbon. Lucie is upstairs whenever her own day has her at home.
- **Bread.** A loaf costs 14 sous on July 10 and 11, then 16, 18 and 20. Honest work (the cabinetmaker's bench, the flour barges, the printer's press) pays 10–13 sous for a whole day at first, and less as the city seizes up. Smuggling wine past the customs wall pays more; so does the street. Bakeries sell out earlier each day (the times are in the pocket map's ledger), so money is not always enough. On the morning of July 12 the landlord's man has been round for the overdue rent, and takes up to 10 sous from your purse. Three hungry nights and the household is turned out. The clock runs at half a game minute per real second: a street walk of 100 m takes about ten minutes of the day, a crossing of Paris under the hour (half that on a hired horse). Jobs, sleep and story scenes jump it forward, so a day takes roughly 40–60 minutes of play. Early for something? Stop at a doorstep stone, a fountain's rim or a tavern bench and rest for half an hour, an hour, two hours, or until the day's next big event (never with the Watch after you, and never past 11:30 pm). The clock stops whenever a card, conversation or the map is open. The workshop hires until 11:30, the barge until noon and the press until 1 pm; a shift ends at the six o'clock bell however late you start. The line under the clock always shows the next deadline (hiring, the bakers' closing, home by midnight), and a warning comes an hour before a job or bakery closes.
- **Aura** (the gold bar) is how far the street trusts you. It decides how many people follow you when you rally them. It grows when you work beside your neighbours, share bread, read the news aloud and stand up for people. **Strike a neighbour and the street warns you once; after that each blow costs Aura (4, then 8), half your crowd walks away, and a fourth blow loses you all of it.** The count fades by one every three hours you keep your hands to yourself. Several key events (the barrière, Saint-Lazare, the Abbaye) need a crowd. Hold Rally (Q, or the RALLY button on a phone) to send your followers home when you are done with them; a tap still rallies.
- **Heat** (the fleurs-de-lis) is the garrison's interest in you: the Watch, then the Gardes Françaises (who may come over to your side if you rally them), the Royal-Allemand cavalry (they can't follow you into narrow lanes), and finally the Swiss Guards. You lose them by breaking line of sight, hiding in alleys, lying low in a tavern, or losing yourself in your own crowd: with three or more followers round you, soldiers have to come much closer to pick you out, and the heat fades faster. A large armed crowd fights soldiers alongside you, and makes most of them lose their nerve.

## How involved you are

You are living in a city in the middle of a revolution, and you choose how much of it to join.

- **Compulsory:** bread every night; the news of Necker's dismissal on July 12 (it reaches you wherever you are); and the Bastille on July 14 (by late afternoon the whole Faubourg carries you there).
- **Optional:** the procession and the cavalry charge, burning the barrière, Saint-Lazare, and the Invalides. For each, Toinot, a 13-year-old apprentice from your stair, runs up with the news. You can go with him, go and send him home, or both stay out of it. Skipped events still happen; you can watch the smoke from the towers of Notre-Dame, or hear the guns from across the city.
- **Toinot** follows you to the Bastille whatever you chose before. If you took him along to three or four of the optional events, he is wounded there.
- **Or keep your head down:** piecework at the timber yard (1 sou a load, about 1½ hours each, up to 5 a day), favours for neighbours, pamphlets. Honest work is deliberately a losing game: wages fall as bread rises (the barges, the press and the timber trade all slow down as Paris seizes up). A dawn-to-dusk honest day covers the loaf on July 10–11, falls short from July 12, and pays a quarter of the loaf on July 14.
- **Small errands for Aura:**
  - neighbours wave you over (gold marker): carry a load, gather spilled apples, find a lost child, stand up to the Watch, mend a stool or a shutter (you are a joiner, after all), or read a letter from home aloud for someone who cannot read. The letters carry the news of 1789: the hail that ruined the 1788 harvest, the regiments camped round Paris, rumours of brigands in the countryside;
  - July 10–12: on the Quai de la Ferraille by the Pont-Neuf a recruiting sergeant is plying a drunk apprentice with wine to take the King's coin (eight years' service). Talk the boy out of it, pay for his wine, or call the quay down on the sergeant;
  - July 13: carry paving stones to the barricade in the Faubourg Saint-Antoine.

## Notre-Dame and the Abbé Vallée

The Île de la Cité sits in the middle of the Seine, reached from the Place de Grève by the Pont Notre-Dame, whose houses had been pulled down in 1786. On it stand the cathedral, with the Hôtel-Dieu hospital beside the parvis.

- **The cathedral:**
  - Walk in through the west door (6 am to 9 pm; the suisse puts you out at closing time).
  - The nave has its rows of chairs, the flags taken in Louis XIV's wars hanging high up, the organ over the door, and the marble choir of the Vow of Louis XIII.
  - The windows are clear glass. In the 1700s the canons had most of the medieval stained glass taken out to light the church, and only the three great roses kept their colour. The sun falls through the windows onto the floor and the chairs at the hour it is outside, in shafts from the high windows, and around midday the south rose throws its reds and blues into the transept.
  - Light a candle at the Virgin's altar for a sou, or sit an hour in the cool.
  - A small door at the foot of the north tower leads up to the lookout over Paris.
- **The Abbé Vallée** (an invented character) is one of the poor chaplains who say Mass at the side altars. He stands by the Virgin's altar at the crossing, July 10–13, and is a patriot. Ask him why a priest takes the people's side and he explains the tithe, and the parish priests who joined the Third Estate on June 22. He has errands for Aura:
  - *The Curés' Letter* (July 10–12): carry a letter from the patriot priests to Maître Brune, the printer at the Palais-Royal. You get a pamphlet for it.
  - *Bread at the Church Door* (once a day, July 10–13): hand three poor-box loaves to the poor sitting by the portals. The last one tempts you, because your own family is hungry too. Keep it and the Abbé will not ask you again.
  - *The Wounded at the Hôtel-Dieu* (the evening of July 14, after the Bastille): splint a leg and carry water for the wounded laid out on straw before the hospital door.

## The street

Between jobs there is a whole city to poke at:

- **Animals:**
  - pigeons go up and hens scatter if you run at them;
  - cats bolt from their doorsteps, and ducks paddle away from the quay;
  - stray dogs bark at soldiers and chase the pigeons, and one may follow you around if you stand quietly beside it;
  - swifts scream over the rooftops at dusk.
- **Knocking things about:**
  - smash crates and barrels (just for the fun of it: there is nothing inside);
  - kick the street children's ball, and they'll pass it back;
  - run into a market stall and the apples go everywhere (gather them up and the stallholder will thank you);
  - barge into someone and their hat flies off;
  - splash through the gutter;
  - take a swing at a lamp post and the lantern breaks (the Watch won't like it).
- **Mind your head:** a shout of *"Gare l'eau !"* means a pail is about to be emptied from an upper window.
- **Mind your feet:** in about one game in seven, a horse at a livery post leaves you something to step in. If you do, a *décrotteur* will clean your shoes for a sou. These boot-cleaners, mostly boys from Savoy, worked the corners of a city deep in mud and dung.
- **Carts:** a wagon you have taken (the hoarder's flour, the grain of Saint-Lazare) can be driven from the box instead of led: walk up to it and press `E`. At the Halle the porters unload it and the neighbourhood goes home with flour.
- **Fishing:**
  - Old Mathurin on the quay by the Port Saint-Paul sells a line for 2 sous.
  - Cast from any quay or bridge, strike when the float goes under, and sell the catch to the fishwives at Les Halles.
  - While you fish, the camera looks down the line at your float and a panel says what it is doing: a nibble (wait), a bite (strike before the bar runs out), or what came up on the hook. On a phone the big button strikes; walk away to stop.
  - Fish are priced in liards (a quarter of a sou), so a dawn-to-dusk day on the river earns about half a loaf: honest, patient, and not enough.
  - Fishing rights on the Seine belonged to the Crown, but nobody chased a poor man with a line.
- **Boating:**
  - A *bachot*, a little flat-bottomed boat, lies tied up at the steps of the Port Saint-Paul, free to take. It stays wherever you leave it and is back at the steps each morning (a blue marker shows where it is).
  - Scull it from the stern (steer as you walk; the current carries you downstream), fish from it, and step ashore at any quay or on the Cité.
  - The bridges' arches are too dangerous for a bachot, and customs men watch the river at the city's edge.
  - On the water you'll pass firewood rafts drifting down from the Morvan, a fisherman casting his net, and washerwomen beating linen on a floating wash-house near the Pont-Neuf.
- **Listening:** neighbours chatting in the street trade the day's news and rumours as you pass, and old folk on their doorsteps remember worse times. The rumours are drawn from what actually happened, and what people believed, that week.
- **Shows:**
  - a Polichinelle puppet booth at the Palais-Royal and another on the Boulevard du Temple;
  - ballad-singers with hurdy-gurdies on the Pont-Neuf and at the Marché d'Aligre, selling song-sheets for a sou.

  Paris shut its theatres on July 12 in mourning for Necker, and the puppet booths close too.
- **Playing the hurdy-gurdy:**
  - Two Savoyard boys with a hurdy-gurdy and a marmot in a box stand on the rue Saint-Antoine in the Marais and on the rue Saint-Honoré (9 am to 7 pm, Tuesday mornings only). Ask one for a turn.
  - The instrument lies along the bottom of the screen as one piece: the crank turns the wheel, the wheel sounds the strings, and the strings run into the keybox.
  - Turn the crank with circles of your left thumb (or A, D, A, D… on a keyboard, or mouse circles). The ring round it is green at the right speed (one turn a beat), amber too slow, red too fast. The tune waits until the ring goes green.
  - Then play the notes as they fall onto the four keys (tap them, or H J K L). The tune uses six notes; each falling note sits on a key by the shape of the tune (higher goes right, lower goes left), and the key plays whichever note the tune needs. A long note has a tail: hold the key until it has gone by, as on the real instrument, where a note sounds only while its key is held and the wheel turns.
  - Too slow and the drone fades and the notes stay silent; too fast and the wheel squeals.
  - People stop to listen. At the first note two come up the street; every six notes in a row brings one more, up to a limit that grows with your Aura and is two higher at dinner time (12 to 2) and in the evening (5 to 7). Passers-by nearby stop and turn to watch. Three misses in a row and someone walks off (the first may tell you what they think of your cranking). Play ten in a row and the grown-ups sway and the children clap.
  - At the end: +1 Aura for each listener who stayed (at most +6; half for another song at the same corner the same day). If four or more stayed, a sou lands at your feet; the boy takes his half. At most two sous a day from busking.
  - Play “Ah ! vous dirai-je, maman” with twelve notes in a row and the boy will lend it for his other tune, “Malbrough s’en va-t-en guerre” (the tune of “For He’s a Jolly Good Fellow”), the song everyone in France was singing in the 1780s. Its notes are quicker, but the crank turns slower: one turn to each long beat of the 6/8.

## Sights, sounds and weather

- Footsteps change with the ground underfoot: cobbles, flagstones, the gravel walks of the Tuileries, grass, dirt, the boards of the attic. In the nave of Notre-Dame they echo; in the gutter they splash.
- Near the Seine you hear the water lapping at the quays, and fountains splash as you pass.
- The crowd murmurs around you, and the hum of the city grows from a quiet Friday to the uproar of July 14. From July 12, roars carry from crowds elsewhere in the city.
- Before the shops open, the streets are full of people on their way to work: water carriers, market women with baskets and, on Friday and Saturday, joiners with their mallets and planks. Smoke rises from the chimneys down the street, thickest at breakfast and supper.
- Morning mist lies on the river and its quays. Haze softens the distance and takes the colour of the sky behind it, gold toward a low sun.
- Trees stir in the breeze. Wet gutters and window glass mirror the sky, and after dark the gutters catch the lantern light.
- The streets are muddy where the traffic churns them: at the market stalls, round the fountains, outside the livery stables. Puddles lie in the low places and mirror the sky, or the lanterns after dark, and you splash through them.
- The lawns of the Palais-Royal, the Tuileries and the Invalides are worn bare along their edges and greener in the shade of the trees, and up close the gravel walks show their stones.
- Rain has streaked the walls below the sills and cornices, chimneys are black with soot, and the damp climbs the walls near the river.
- After dark the windows are lit by tallow candles or oil lamps: a dim amber, brightest near the flame, flickering, and their glow falls on the walls and the street. Light cost money, so most households are in bed by midnight and their windows (and those windows' reflections in the Seine) go dark.
- The streets are paved with sandstone setts laid in uneven courses. Straw and horse dung lie by the gutters, peelings round the market stalls, ash and broken crockery at the doorsteps, shavings in the joiners' yard; the gardens and the grand squares are swept. Loose handbills blow along the street, more each day and most of all round the Palais-Royal, and fly up when you run past them.
- Shops have small-paned windows over a board for their wares, and canvas awnings with a hanging flap, some of them striped.
- The houses along the quays stand upside down in the Seine, broken up by the ripples, and at night their lit windows shimmer on the water.
- The colours are graded the way a painter of the time saw the city (Hubert Robert painted Paris in these years): warm sunlight, cooler shadows, quieter greens.

## The five days

1. **Friday, July 10: An Ordinary Day.** Nothing happens except the price of bread. This is the baseline.
2. **Saturday, July 11: Rumours.** Troops around Paris; the news-reader at the Palais-Royal. That afternoon at Versailles the King dismisses Necker, and Paris doesn't know yet.
3. **Sunday, July 12: To Arms!** The news arrives; Camille Desmoulins on the café table; the green leaf cockade; the procession with the busts of Necker and Orléans; the Royal-Allemand charge; the barrières burn at night.
4. **Monday, July 13: The Paris Militia.** The tocsin, the blue-and-red cockade, gunsmiths looted, pikes forged, the grain of Saint-Lazare carried to Les Halles.
5. **Tuesday, July 14: Powder and Stone.** Muskets from the Invalides (optional), then the Bastille (compulsory): the drawbridge chains, the cannon of the Gardes Françaises, the Governor's note, and a choice about the Marquis de Launay.

Side activities (14 in all): the cabinetmaker's shift, unloading the flour barge, the hand-press, the water-carrier's yoke, reading the news aloud, bread for the widow, midnight wine smuggling, the hoarder's wagon, the underground press run, freeing the Gardes from the Abbaye, the price-gouging baker (pay, or lead a *taxation populaire*), rescuing a wounded orator, ringing the tocsin at Saint-Gervais, and forging pikes. The pocket map (`M`) lists what is open at the moment.

## For teachers

> **Liberté City is free, from [History Sims on Teachers Pay Teachers](https://www.teacherspayteachers.com/store/history-sims).** The store sells browser-based history simulations for grades 6–12, from ancient Rome to the Gilded Age. They run on Chromebooks with no student logins, and most come with a student packet and teacher guide. Good follow-ups to this game: *French Revolution Simulation & Inquiry: Estates General to Reign of Terror*, and *Death of Marat*, a Reign of Terror mystery. The game's own **For Teachers** card links to the store as well.

- **What students hand in:** the game ends with a *Historical Record & Debrief*: the student's choices and day-by-day ledger, what really happened on each day, what the game changed or simplified, and three discussion questions with answer boxes. **Copy Summary** puts all of it, answers included, on the clipboard as plain text for an LMS. There is also a Print button.
- **What it is meant to teach:** that July 1789 grew out of a subsistence crisis (two deliberately uneventful days establish the wage-and-bread squeeze before Necker's dismissal); that revolutionary crowds formed through trust and had their own ideas of justice; the sequence and geography of July 12–14; and the hard edge of popular justice in the death of de Launay.
- **Saving:** progress saves automatically in the browser (`localStorage`, one save per browser) and the title screen offers **Continue**. If a household is turned out, the student can retry that day.
- **Save codes:** Pause → **Save code** gives a block of scrambled text holding the whole game (place, day and hour, purse, Aura, story so far). Paste it into **Enter a code** (pause menu or title screen) to return to that moment, on any computer. Useful when school machines clear their browser data.
- **Secret codes:** the same box accepts `rosebud` (+1000 sous), `maincharacter` (full Aura) `###day1` to `###day5` (jump to that day) `hurdygurdy` (straight to the Marais hurdy-gurdy with the song started, for trying the minigame) and `malbrough` (the same, with “Malbrough s’en va-t-en guerre”). Any code used, and the day a game started on if earlier days were skipped, is shown at the top of the Historical Record and of Copy Summary, so it shows up in what students hand in.
- **Content note:** violence is stylised and not graphic, but the killing of de Launay is described in words, as in the historical record. The game says so just before the scene; with younger classes (11–13) it is worth a word beforehand.
- **Simplifications** (also listed in the debrief): the money is scaled down; the official bread price stayed near 14½ sous, and the rising price stands in for shortages and queues; Paris is compressed to about a tenth of its size; one man takes part in events that involved different crowds in different quarters; the Abbaye jailbreak really happened on June 30; and a player whom the whole Faubourg trusts can, with difficulty, change what happened to de Launay, which history did not allow.

## Technical notes

- One file, `index.html`: HTML, CSS and JavaScript, with procedural geometry, textures (canvas) and Web Audio sound effects. The only external request is Three.js r128 from cdnjs.
- Sound is synthesised: footsteps, water, fountains and the crowd are filtered noise, and a convolution reverb gives the nave its echo.
- The haze and river mist replace Three.js's fog shader chunks. The haze is summed along each line of sight through air that thins with height, and coloured like the sky dome.
- The colour grade is applied in the same chunk, after the haze, and in the sky shader, so the haze and the sky still meet at the horizon. Low compiles it out of the shaders altogether, since a switch inside them would still cost the work.
- The river's reflections follow each reflected ray to the fronts of the houses on the bank it is heading for. Each bank's skyline (how far back the fronts stand, and how tall they are) is read once from the city's collision boxes.
- A lit window is one quad whose four corners carry the candle's light. Its green-to-red ratio is the same at every corner, so the shader can read it as the window's own number to flicker the flame and put it out later in the night; the glow on the wall reads the same number.
- The litter is one mesh of decals from an eight-tile canvas atlas (one draw call), laid from its own random stream so the city's layout never changes.
- In the nave, the windows' light is an atlas of the glass, drawn as the light it lets through. Each surface traces the sun's ray back to the wall it came through.
- Neighbours with a week of their own are being added, following the brief in `docs/cast-batch-1.md`. The engine is in; the characters are not yet. All clock time, whether it runs second by second or jumps hours, now passes through one function, so anything a neighbour was due to do in that time happens once, in order, even while the player is elsewhere or skips a day with a code. Their state rides in the save code, and their choices come from a random stream seeded in the save, so a code replays them the same way.
- Save key: `liberte-city-save-v1`. Mute preference: `liberte-city-mute`. Graphics level: `liberte-city-gfx`.
