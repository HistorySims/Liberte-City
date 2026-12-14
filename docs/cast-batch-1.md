# Liberté City: five intertwined lives (Claude Code prompt, batch 1)

Dec 13, 2026 · @Tim

## Your task

Add five intertwined side characters to *Liberté City*, the single-file game in this repo. Each one lives through Friday 10 to Tuesday 14 July 1789 on their own. The player can meet, help, fail or ignore them. All five already exist in the file in some form: you are deepening them, not inventing strangers.

| Character | Exists today as | Becomes |
| --- | --- | --- |
| Mère Catherine | The water-carrying favour (`gigWater`) | An old herring-seller whose care depends on neighbours drawn into the revolution |
| Mère Angélique | The hoarder's-wagon quest-giver at Les Halles, plus the unnamed fishwife stall | A dame de la Halle who enforces the just price, then has it enforced on her |
| Lucie Moreau | Jean-Baptiste's sister, seen at home | A seamstress who loses her work and starts selling cockades |
| Jeanne and Antoine | The laundress and the jailed Garde in `gigGardes` | Young lovers whose marriage is blocked by the army and the law |
| The Abbé Vallée | The patriot chaplain in Notre-Dame | A priest caught between the people's cause and his Church at Saint-Lazare |

Build it as the first batch of many. The next five characters must arrive as data and dialogue, not new engine code.

### What the player should feel

- Paris is full of people with their own week, and the player walks into the middle of it.
- Everyone is chasing bread too, and everyone knows the old order is breaking. They read the same news differently.
- Choices stick: a neighbour remembers, the market talks, and a priest goes quiet.
- A kid who meets someone on Friday and again on Tuesday finds a changed person whose situation explains itself in one line.

### Design rules

1. **Show, don't tell.** No new bars, meters, numbers, relationship tabs or "+Trust" toasts. Standing shows through how people stand, greet, gossip, follow and price things.
2. **Real, not soap.** Stakes are bread, rent, work, the law, permission and safety. No secret parents, love triangles, villains, deaths among the five, or tidy endings where history stayed open. Every obstacle has a reason a historian would recognise.
3. **Rooted in sources.** Invented people, real institutions and practices. The debrief says which is which.
4. **Lives go on without the player.** Every beat has an offstage outcome that the character decides.
5. **The player changes outcomes, not history.** Side stories never change bread prices, the troops, Necker, the sack of Saint-Lazare or the fall of the Bastille.
6. **One real moral test per character.** Each costs something: sous, time, someone else's trust, or being at a historic event.

### Voice

- Match the file's existing dialogue: short lines, plain English, curly quotes and apostrophes (’), French words only where the game already uses them (Mère, Abbé, sou, liard, Garde).
- Audience is grades 6 to 12. No sexual content. The Palais-Royal's reputation is hinted at only as "no place for a girl". Injury is described plainly, never graphically.

## Hard constraints

A player who ignores every side character must get exactly today's game: same bread loop, same story, same frame rate.

**Do not change**

- `DAYS` (prices, sold-out hours, queue times), `endDay`'s feeding rules, `crowdCap()`, the Necker scene, `INVITES`, `bastilleMission`'s steps, and the debrief's three questions.
- Story flags are read-only to cast code: `necker`, `charged`, `burn_trone`, `militia`, `lazOpen`, `armed`, `atBastille`, `chains`, `fallen`, `bastilleDone`. The one exception is the missed-Bastille path, which sets them through one dedicated function (see "Missing a core event").

**Bread and money**

- No cast beat gives loaves or flour. Fish and herring are never household food.
- No single beat pays more than 6 sous.
- Lucie's contributions to the household purse are capped at 8 sous for the whole week.
- Mère Angélique makes at most one loan to the player (4 sous). It must be repaid or it costs her trust.

**The story comes first**

- While a story mission runs (`RT.mission.story`), cast prompts hide. Any cast beat whose window closes during it resolves offstage.
- Cast beats never start while any mission is running. The only additions inside story missions are the Abbé's optional step in lazareMission and Antoine's name and one line in bastilleMission; neither may change a mission's order, timing or outcome.
- Invitations, the Necker news and the forced march to the Bastille keep priority over cast beats. The only override is the player's explicit choice described under "Missing a core event".

**No new interface**

- No HUD element, bar, meter or map marker for cast content in this batch.
- Toasts only for physical events ("You hand over the herring"), never for relationships.
- Any global Aura change from cast content is quiet: `addAura(n, null, true)`.

**Saves and time**

- All new state lives in `G.cast`. Old save codes must load: write `castInit()` to deep-fill missing keys, the way `kidInit()` does, because `fixSave()` only fills top-level keys.
- Character decisions use a seeded RNG stored in `G.cast.seed`, so a save code reproduces them exactly.
- The code must work with the current real-time clock (`CLOCK_RATE` 1.5) and with an action-priced clock where `passTime()` jumps hours. Never assume the clock passes every minute.

**Performance**

- Cast NPCs are fixtures, so they exist only near the player.
- Bystander clusters around a character: at most 4 civilians, 2 on low graphics.
- Throttle per-frame cast work to 3 to 4 times a second.

**Two fixes to existing code**

- The "letter" favour's soldier son is also called Antoine. Rename him Joseph in `LETTERS` (the ask, the letter and the replies).
- `G.flags.lateBastille` is read in three places (`epilogue`, `playerProfile`, `summaryText`) and set nowhere. Replace those checks with the missed-Bastille flag described later.

## Read these first

Everything new plugs into code that already exists. Read each of these before writing anything, and reuse them rather than building parallel systems.

| Hook (search for) | What it does today | Use it for |
| --- | --- | --- |
| `function fixture`, `updFixtures` | Spawns a fixed NPC when the player is within 125 m and `when()` is true | Cast schedules: one fixture per schedule slot, `when` = that slot is active |
| `mkNpc`, `mkCiv` | Named NPC / ambient civilian | Cast characters / the bystanders who cluster round them |
| `setupFixtures` (`N('Mère Catherine'`, `N('Lucie'`, `N('Mère Angélique'`, `N('Jeanne, a laundress'`) | Registers today's versions of four of the five | Replace these entries with cast-driven fixtures |
| `poi({x, z, r, label, use})` | Prompts; a `label` returning null hides it | Every cast conversation and beat |
| `talk(lines, done)` with `[{t, sub, off, fn}]` | Dialogue and choices | All cast dialogue |
| `startMission`, `ST_.go/use/say/info/run/mini/wait/carry/smash` | Step-based missions | Active beats; add a new step type only if none fits |
| `say(a, text)`, `a.wave = 1`, `a.h`, `a.noFace` | Speech over a head and body language | Warm and cold reactions |
| `GOSSIP`, `HEARD`, `updGossip`, `speakLater` | Two neighbours trade lines within earshot | Rumors about the player and the cast |
| `BARKS`, `updBarks` | One-line street talk | Short rumors |
| `MEMORIES` | Old folk on doorsteps | Mère Catherine's memories |
| `MORNING` + the rent insertion inside `startDay` | Morning dialogue | One morning line about a neighbour |
| `nightCard` | The day's reckoning | One "heard on the stair" line |
| `ledgerHTML`, `taskListHTML`, `SIDE` | Pocket ledger | A prose list of promises |
| `updateClock`, `passTime`, `timeWarnings` | Clock and hour checks | The cast time hook |
| `endDay` | Night | Day-end resolution of cast beats |
| `INVITES`, `startInvite`, `deliverInvite`, `kidGoHome` | Toinot runs to find the player | Model for a runner who brings urgent cast news |
| `forcedBastille`, `homeMenu`, the attic supper (search "Lucie will not let you") | Keep the player from skipping the Bastille | The missed-Bastille path |
| `jumpDay`, `applyCheat` (`###dayN`) | Skip days with a code | Must resolve skipped cast days offstage |
| `playerProfile`, `bastilleText`, `summaryText`, `showDebrief`, `epilogue` | Debrief | New "People of your quarter" section and the "were you there" logic |

**Existing content each arc extends:** `gigWater`, `sellFish` and the unnamed 'Fishwife' stall fixture in `setupFish`, `gigWagon`, `unloadScene`, `gigGardes`, `lazareMission`, `electorTalk`, the `STONES` errand, `talkAbbe`, `letterMission`, `almsMission`, `woundedMission`, `bastilleMission` (its Gardes `m.gd`), and `LETTERS`.

## Architecture

One table of characters (`CAST`), one list of beats (`CAST_BEATS`) and five small runtime hooks carry every character. Put it all in a new section, `CAST · PEOPLE OF THE QUARTER`, after section 10 (Missions). The sketches below show shape, not finished code: fit them to the file's style.

### State, saved in `G`

```js
// newGame(): add  cast: castNew()
function castNew() {
  return { v: 1, seed: (Math.random() * 2 ** 31) | 0,
    rel: {}, st: {}, done: {}, out: {}, met: {}, heard: {},
    rumors: [], promises: [], log: [], greeted: {} };
}
// castInit(): like kidInit(). Create G.cast if missing, deep-fill every key,
// and fill G.cast.st[id] from CAST[id].init() for each character.
// Call it from beginGame (resume and new), from jumpDay, and at the top of every cast hook.
const castRand = key => mulberry32(G.cast.seed ^ hashStr(key))();   // same key, same answer, every reload
```

- `rel[id]`: hidden integer from −5 to +5, starting at 0. Never shown anywhere.
- `st[id]`: the character's own state (health, stock, where they are, what they decided).
- `done[beatId]`: `'player'`, `'offstage'` or `'missed'`.
- `out[id]`: the outcome key the debrief and epilogue read.
- `met[id]`: the day the player first spoke to them. Morning lines, night lines and the debrief only mention met characters.
- `log`, `rumors` and `promises` hold short ids, never prose: a log entry is `[day, code]`, a rumor is `{ id, from, born }`, a promise is a beat id. The words live in static tables (`CAST_TEXT`, `CAST_RUMORS`), whose entries may be functions of state. Save codes stay short, and you can rewrite any line later without breaking old saves.

### Characters

```js
const CAST = {
  catherine: {
    name: 'Mère Catherine', net: 'stair', allies: ['angel', 'lucie', 'abbe'],
    init: () => ({ health: 3, water: [], herring: null, buckles: null, end: null }),
    slots: [   // first slot whose test passes is where she is; one fixture per slot
      { at: LOC.catherine, h: -1.57, when: s => !s.end && hour() > 6.5 && hour() < 21 },
      { at: LOC.fountain, h: 0, when: s => s.fallen && !s.found }
    ],
    gravity: s => s.health >= 2 ? 2 : 0,      // neighbours standing with her right now
    warm: ['Jean-Baptiste! Come here and let me look at you.'],
    cold: ['Hm.'],
    perk: 'rumorAmp'
  },
  // angel, lucie, jeanne, antoine, abbe: same shape
};
```

### Beats

```js
const CAST_BEATS = [{
  id: 'cat-herring', who: 'catherine', day: 0, from: 8, to: 18,
  ready: s => !s.herring,          // may the player start it now?
  label: () => 'Ask Mère Catherine if she needs anything else',
  play: () => { /* talk() / startMission(); finish with castDone('cat-herring', 'player') */ },
  offstage: s => { /* runs once when the window closes unplayed: the character decides */ },
  cold: 'One line that tells a first-time visitor what is going on'
}];
```

- Every beat has an `offstage`. It must be deterministic, given the state and `castRand(beat.id)`.
- Windows are in game hours. A beat can also be keyed to a story flag (`G.flags.necker`) instead of an hour.
- A character's prompt (`poi` label) offers the first ready beat. With none ready, it offers plain talk built from the character's current state.
- The `cold` line is spoken the first time the player talks to a character on any day after their first beat. It makes cold entry on day 4 legible without the earlier days.

### The five hooks

1. **Time.** Route all clock movement through one function, `advanceClock(min)`, used by both `updateClock` and `passTime`. It calls `timeWarnings(h0, h1)` (so a 6-hour shift still sounds the bells) and `castTick(h0, h1)`. `castTick` closes every beat whose window ends inside the jump and fires timed decisions ("Catherine goes to the fountain at 14:00") in time order.
2. **Night.** `castDayEnd(d)` at the top of `endDay`: close any open beats of the day, apply overnight decisions, choose tomorrow's morning line. `jumpDay(d)` runs `castDayEnd` for each skipped day with the player absent.
3. **Relationships.** `castRel(id, delta, why)` clamps to −5..+5 and logs `why` as a short code in `G.cast.log`. When `|delta| >= 2`, each ally moves `Math.round(delta / 2)`. One hop only, never recursive. Thresholds: warm at 3 or more, cold at −2 or less.
4. **Presence** (throttled to 0.3 s). Within 8 m of a cast NPC who is not in a scene:
   - Warm: turn to the player, `a.wave = 1`, one warm line per day.
   - Cold: turn away and set `a.noFace` until the player is 12 m off, one cold line per day.
   - When a cast fixture spawns, spawn `gravity(s)` civilians within 2.5 m, facing the character; kill them with the fixture. A crowd round Lucie on Monday is how the player learns she has become someone.
5. **Rumors.** `castRumor(id, from)` stores the rumor's id, its district and its birth time (`day * 1440 + clock`). The words come from `CAST_RUMORS[id]`.
   - Reach: its district at once, neighbouring districts after 3 game hours, the whole city next morning. Expires after 2 days.
   - Two-line rumors join the options in `updGossip` for listeners in reach. One-liners replace a `BARKS` line 15% of the time in `updBarks`.
   - Caps: never two cast rumors in a row, at most one cast rumor in four exchanges, each heard once (`G.cast.heard`). The historical `GOSSIP` is the lesson; cast rumors must never crowd it out.

### What standing buys (each a moment, never a number)

| Character | When warm, the player sees |
| --- | --- |
| Mère Angélique | Rallying at Les Halles brings up to 2 market women beyond `crowdCap()`; one shouts "Angélique says he’s all right!" |
| Mère Catherine | Good rumors about the player start in the Faubourg first, and so do bad ones when she is cold |
| The Abbé | Once a day from Monday, a militia patrol at Heat 1 lets the player go: "The Abbé Vallée’s joiner. Go on." |
| Antoine | From Sunday, hostile Gardes within 15 m lower their muskets as if `gardesFreed` were set |
| Lucie | At home in the evening she passes on one true piece of news from the queues |

### Morning, night and ledger

- **Morning:** at most one line about a met character, inserted the way the rent line is, spoken by Marguerite or Lucie.
- **Night card:** at most one line, under "Heard on the stair", in the voice of gossip.
- **Ledger:** a short "You said you would…" list from `G.cast.promises`. A promise that expires undone costs `rel −1` and starts a rumor ("He said he’d come.").

### Rumor geography

Start from this adjacency, which covers all 19 names `districtAt()` returns. Treat it as two-way: if A lists B, rumors also travel from B to A. In the game, the Pont Royal lands in The Tuileries and the Pont Neuf in The Quays.

| District | Rumors reach next |
| --- | --- |
| Faubourg Saint-Antoine | The Bastille, Outside the Walls |
| The Bastille | Faubourg Saint-Antoine, The Marais, The Boulevards, The Quays |
| The Marais | The Bastille, Place de Grève, Old Paris, The Boulevards, Northern Faubourgs |
| Place de Grève | The Marais, Île de la Cité, The Quays, Old Paris |
| Les Halles | Old Paris, Palais-Royal, The Louvre, The Boulevards |
| Old Paris | Les Halles, The Marais, Place de Grève, The Quays, The Boulevards |
| Palais-Royal | Les Halles, Saint-Honoré, The Louvre, The Tuileries |
| Saint-Honoré | Palais-Royal, Place Louis XV, The Tuileries, The Boulevards |
| The Louvre | Palais-Royal, Les Halles, The Quays, The Tuileries |
| The Tuileries | The Louvre, Place Louis XV, Palais-Royal, Saint-Honoré, Faubourg Saint-Germain |
| Place Louis XV | The Tuileries, Champs-Élysées, Saint-Honoré |
| Champs-Élysées | Place Louis XV, Outside the Walls |
| The Quays | Place de Grève, The Louvre, Old Paris, Île de la Cité, The Bastille, Faubourg Saint-Germain |
| Île de la Cité | The Quays, Place de Grève, Faubourg Saint-Germain |
| Faubourg Saint-Germain | Île de la Cité, Les Invalides, The Tuileries, The Quays |
| Les Invalides | Faubourg Saint-Germain, Outside the Walls |
| The Boulevards | Northern Faubourgs, The Marais, Old Paris, Saint-Honoré, The Bastille, Les Halles |
| Northern Faubourgs | The Boulevards, The Marais, Outside the Walls |
| Outside the Walls | Faubourg Saint-Antoine, Northern Faubourgs, Champs-Élysées, Les Invalides |

## Character 1 · Mère Catherine

An old herring-seller whose world shrinks as the city rises. Her story asks who carries the water when everyone has gone to the revolution.

**Who she is.** Catherine Bourdon, about seventy, widow of a market porter. She sold herring at Les Halles for forty years, a harengère, until her legs gave out two winters ago. She is godmother to Mère Angélique, who now holds her old place at the fish market. She lives alone on the second floor of the Moreaus' stair (`LOC.catherine`). The Auvergnat water-carrier wants 2 sous a load; mostly she cannot pay.

**Her bread.** A few sous from spinning, Angélique's Friday herring, and what the stair spares.

**What she knows.** The Flour War of 1775. The old belief that the King's men buy up grain to starve Paris. The Réveillon shooting in April, on this street. She trusts the King, fears fire and soldiers, and expects every riot to end the way the last ones did: with hangings, and bread just as dear.

**Grounding.** Most Paris water-carriers were Auvergnats. Rent was due by the quarter, collected by a principal tenant. The Mont-de-Piété (rue des Blancs-Manteaux, opened 1777) lent money on pledges. The famine-plot belief is in Kaplan. Réveillon's riot is on her doorstep.

### Her state and her own decisions

- `health` 3 to 0. `water[d]`: who brought it that day (`jb`, `lucie`, `toinot`, `self`, nobody). `herring`, `buckles`, `sill`, `fallen`, `found`, `end`.
- **Water.** If nobody has brought water by 15:00, she goes down herself: `health −1`. Default carrier: Toinot at 14:00 on days 0 to 3, unless he is out with the player at that hour (RT.kid is set). On day 4 nobody comes. Once Toinot has been, the player's water favour closes ("Toinot filled them, bless him") and her other asks stay open.
- **Tuesday.** If `health <= 2` and no water by 14:00 (one day of fetching her own water is enough), she goes to the Trogneux fountain (`LOC.fountain`) herself and falls.

### Her week

| Day | Without you | With you | Leaves behind |
| --- | --- | --- | --- |
| Fri 10 (a fish day) | Toinot carries her water. Angélique sends the herring with a porter. | Existing `gigWater` (closed if Toinot has already been). Either way she asks: "Tell my Angélique at the Halle her godmother wants her Friday herring." Angélique hands over a salt herring in paper. While you carry it, any market woman's prompt offers "Sell the herring (2 sous)". Nothing urges you to. | Delivered: `rel +2` (Angélique +1 as ally). Sold: +2 sous, `rel −3`, and a rumor at Les Halles next day. |
| Sat 11 | On Sunday morning she sends Lucie to the Mont-de-Piété with her husband's silver buckles, and Lucie starts her day late. | 9:00 to 17:00: "The July quarter is due, and Picard wants it. They lent thirty sous on these once. Bring me what they give, and the ticket." New Mont-de-Piété prompt in the Marais (place with `NAV.nearestFree` near x 80, z −30; open 8:00 to 17:00). It lends 24 sous and gives a ticket. Back at her door: hand over all 24, or "Keep 4 back. She can't read the ticket." (sub: "Lucie can."). | `buckles = { sous, skim }`. A skim stays hidden until Lucie reads the ticket on Monday. Optional, unmarked: her memory of 1775 on the step. |
| Sun 12 | She watches the glow over the Barrière du Trône from her window. Widow Tessier sits with her. | 20:30 to 23:30, near home: "Is it the Faubourg burning?" Tell her the truth, tell her it is a bonfire, or sit an hour with her (`passTime(60)`, `rel +1`). If you burned the barrière (`G.flags.burnedByYou`): "You smell of smoke, Jean-Baptiste." `rel −1`. | The first place two networks pull apart: the barrière fed the household and frightened her. |
| Mon 13 | The barricade men want her sill for paving stones to drop on cavalry. She refuses; they take it anyway. Toinot brings water if he is home. | While the `STONES` errand is open, she calls you over: "They want my window. Should I let them?" Ask her for the Faubourg's sake: she agrees if `rel >= 1` ("My husband carried heavier."). In the evening Lucie reads her the pawn ticket. | `sill`. A found-out skim: `rel −4` Catherine, `−2` Lucie, a rumor on the stair. |
| Tue 14 | By 14:00 nobody has brought water. If `health <= 2` she falls at the fountain. Lucie finds her if Lucie is in the Faubourg; otherwise Widow Tessier at 18:00 (`end = 'home'`). If neither can (Lucie at the Bastille, Widow Tessier at the Hôtel-Dieu with a wounded Toinot), a militia patrol carries her to the Hôtel-Dieu at 19:00 (`end = 'hotelDieu'`). | If you are free in the city when she falls, a runner finds you (the `startInvite` pattern): Lucie if she is home ("I can't get her up the stairs alone!"), otherwise a neighbour's child: "Mère Catherine fell at the fountain!" Choices: "Go to her" (sub: "If you stay with her, you will not be at the Bastille."), "Run for Widow Tessier, then go", or "I can't." Staying takes you onto the missed-Bastille path. | `end`, who found her, whether you stayed. |

**Action.** Saturday night's firewood raid is action beat A1.

### The moral tests

- The herring: 2 sous toward your own loaf, or an old woman's Friday.
- The buckles: 4 sous she will never miss, unless someone reads the ticket.
- Tuesday: the Bastille, or her.

### Rumors (two-line gossip unless marked)

- "Somebody sold old Catherine's Friday herring on the way." / "For two sous. What is the Faubourg coming to?"
- "The Moreau boy pawned Catherine's buckles for her." / "Honest to the liard, Lucie says."
- "Thirty sous she was owed, and the ticket says twenty-four came back." / "Ask the Moreau boy where the rest went."
- One-liner: "Mère Catherine went down to the fountain herself. It took her an hour."

### Cold-entry lines

- Sat: "Forty years I sold herring at the Halle. Now I cannot get down my own stairs."
- Sun: "The July quarter is paid, and Picard can go to the devil." (or, if unpaid: "Picard wants the quarter. He can want.")
- Mon: "Every bell in Paris, all night. In seventy-five it ended with hangings."
- Tue: "The Bastille's guns are pointed down my street, and nobody has brought me water."

### Outcomes for the debrief (`out.catherine`)

`home-you`, `home-lucie`, `home-widow`, `hotelDieu`, plus notes for the herring and the buckles. History note: "Most of Paris was not at the Bastille. The old and the sick depended on neighbours, the parish and the Hôtel-Dieu, where patients lay three and four to a bed."

## Character 2 · Mère Angélique

A dame de la Halle who enforces the just price on bakers, then has a crowd enforce it on her. Hers is the moral economy seen from the seller's side of the stall.

**Who she is.** Angélique Ravet, about forty, fish-seller at Les Halles: herring, salt cod and river fish. She holds the market place her godmother Catherine passed to her. She lends sous to half the stalls and keeps every debt in her head. She cannot read and counts faster than any clerk. She loves "the good King", hates hoarders and the Queen's party, and trusts Necker.

**Her bread.** Better than the Faubourg's: she eats what she cannot sell. But her customers cannot pay, the wholesaler wants cash, and the barges are held up at the barrières.

**Grounding.** The dames de la Halle held royal privileges and a public voice. A deputation of them spoke at the National Assembly on 31 December 1789, and in October they led the march to Versailles. Friday was a meatless day, the fish trade's busiest. The taxation populaire is Thompson's moral economy. Saint-Lazare was one of the few houses allowed to store wheat before sale.

**Merge.** She replaces the unnamed 'Fishwife' at the stall in `setupFish`: `sellFish` speaks as her once she is met. Her existing fixture at `LOC.angel` and `gigWagon` stay hers. Put the wagon prompt on her, wherever she stands.

### Her state and her own decisions

- `standing` 1 to 4: how many stall women stand round her (her gravity). Wagon stopped +1, grain sold fairly +1, wagon escaped −1, yielded at her stall −1.
- `debts`: what the player and Lucie owe her. `wagon`, `stall` (`held`, `yielded`, `shared`), `soup`.
- **The wagon.** If nobody stops it by the end of Monday, `wagon = 'escaped'`.
- **Her stall on Monday.** She holds her price if `standing >= 3`, and yields otherwise.
- **Tuesday evening.** She takes her unsold fish to the Hôtel-Dieu if she has met the Abbé or heard about the wounded (from the player, Lucie or a rumor). Otherwise she salts what she can and gives the rest away at the Halle.

### Her week

| Day | Without you | With you | Leaves behind |
| --- | --- | --- | --- |
| Fri 10 (fish day) | Her busiest day. "Necker will bring grain, you'll see." She sends Catherine's herring with a porter. | Hands you Catherine's herring to carry. Buys your Seine fish at 1 liard more each, Fridays only. After 17:00, if you are short of the loaf and `rel >= 1`: "Here. Four sous. Pay me Monday." Once only; it goes on the promise list. | Loan, herring, first meeting. |
| Sat 11 | "The King is good. It's the ones around him." | The existing hoarder's wagon (`gigWagon`, Saturday to Monday). Stopping it: `rel +3`, `standing +1`. | `wagon`. |
| Sun 12 | After the Necker news she joins the procession of the busts with the market women. Rumor: "Angélique carried black crêpe for Necker all the way to the Tuileries." | If you join the procession (`marchMission`), she is a named marcher, swearing at Lambesc's cavalry. | Her loyalty starts to strain: "Who told the King to send Necker away? Not God." |
| Mon 13 | Saint-Lazare's grain reaches the Halle au Blé and she runs the sale "at fourteen and a half, as the law says". She calls in debts. From 15:00 to 18:00, apprentices crowd her stall demanding fish at "the people's price"; she decides by `standing`. | If you brought the grain: `rel +2`, `standing +1`. She asks for her 4 sous. At the stall crowd you choose: **stand with her** (`rel +3`; the apprentices mutter); **"The people's price!"** (`rel −3`; she pays the difference herself); or **broker a price**, offered only if `rel >= 2` and Aura `>= 35`. Brokering is the only outcome where both sides keep faith with you. | `stall`. Rumors on both sides. |
| Tue 14 | The market is half empty; everyone is at the Bastille. At 19:00 she does what her rule decides. | At the Hôtel-Dieu door: "Fish soup for the conquerors. The bread they'll have to find themselves." | `soup`. |

**Action.** Monday's confrontation at the stall plays out as action beat A3.

### The moral test

Her stall on Monday asks whose just price counts. She forced Raffin to sell at the people's price. Now the people want hers. There is no free answer: siding with her costs you the young, siding with them costs you the market, and brokering needs trust you must have built earlier.

### Rumors

- "Bertin's flour went out through the Barrière Saint-Martin." / "And Angélique shouted herself hoarse for nothing." (wagon escaped)
- "They taxed Angélique like a baker." / "She'll not forget it, nor who stood by."
- "The Moreau joiner stood with the fishwives." / "Against his own kind? Ha."
- One-liner: "Angélique sends her girls round with fish soup for the wounded."

### Cold-entry lines

- Sat: "Eight sous for a carp nobody can buy. Who are you, then?"
- Sun: "Necker sent away like a lackey. Who told the King to do that? Not God."
- Mon: "Grain from the priests' granary, at the law's price. That is how it should be. Now what do you want?"
- Tue: "Nobody buying, everybody shooting. The fish won't wait for the Bastille."

### Outcomes for the debrief (`out.angel`)

`held`, `yielded` or `shared`; loan repaid or not; wagon stopped or escaped. Epilogue note: "In October the women of the Halle walked to Versailles and brought the King back to Paris."

## Character 3 · Lucie Moreau

Jean-Baptiste's sister loses her sewing work and goes into business selling the revolution's newest symbol. She learns how fast a symbol can change.

**Who she is.** Lucie, seventeen, a seamstress who sews shirts by the piece for Madame Petit, a linen-draper (the "Madame Petit" of Saturday's morning line). She reads well: their father taught both children. She is friends with Jeanne the laundress, who passes her mending. She is proud, practical and impatient with being told where a girl may go.

**Her bread.** Whatever piecework brings, which this summer is nothing. Every sou she earns goes on the household table.

**Grounding.** The *Petition of the Women of the Third Estate to the King* (1 January 1789) asked that men be kept out of women's trades, naming seamstress, embroiderer and milliner, and for free schools for women. Cockade colours moved fast: green leaves on 12 July, the militia's blue and red on 13 July, white added within days. The bookseller Hardy noted people changing the colour of their cockades on the 14th. Women's work and the bread queue as a place for news are in Godineau.

### Her state and her own decisions

- `capital`, `stock { green, bluered }`, `sold`, `price` (2, 3 or 4 sous), `loanFrom` (`jb`, `angel` or none), `where` on Monday and Tuesday, `given` (sous put on the household table, capped at 8 for the week), `lateStart`.
- **Sunday afternoon,** after the Necker news, she buys green ribbon with whatever capital she has: a loan from Jean-Baptiste; failing that, credit from Angélique if Catherine's Friday herring reached her, which is how Lucie met her (selling the herring cuts this thread); failing that, her own 2 sous. She sells green cockades at the Palais-Royal at dusk.
- **Monday morning** green is the Comte d'Artois's livery and nobody will wear it. Her green stock is worthless. She reinvests in blue and red if `capital >= 3`.
- **Price.** 2 sous by her own principle; 3 if the household is going hungry (`G.family < 3`). The player can argue her up or down.
- **Monday afternoon** she goes home at 15:00 to see to Catherine if the player asked her to (a promise); otherwise she sells until 19:00.
- **Tuesday** she stays home if the player asked her to, or if her ribbon money is gone (`capital < 2`); otherwise she sells to the crowd near the Bastille. She cannot know Catherine will fall, so Catherine's health plays no part in her choice.

### Her week

| Day | Without you | With you | Leaves behind |
| --- | --- | --- | --- |
| Fri 10 | Madame Petit has no work: "The ladies are buying nothing this summer." Lucie mends for Jeanne's customers and walks the bundle over herself after supper. | In the morning, at home: "Carry these shirts to Jeanne on her laundry boat, and bring me back four sous." This opens Jeanne's story. At the handover you can keep the 4 sous (sub: "She'll ask Jeanne."). | First meeting with Jeanne. If you kept the money: `rel −3` when Jeanne mentions paying. |
| Sat 11 | Marguerite says the Palais-Royal is no place for a girl, and Lucie stays home, furious. | "Take me. Maman won't say no if you're with me." Walk her there (a `go` step with her following). She hears the news-reader and quotes the women's petition to you: men are sewing shirts, and nobody petitions for the seamstresses. | `rel +2`; she knows the Palais-Royal. |
| Sun 12 | After the news she follows her rule for capital and sells green cockades at the Palais-Royal at dusk. If she ran Catherine's pawn errand, she starts late and sells less. | At home or the Palais-Royal: "Leaves wilt by tonight. A ribbon lasts. Lend me four sous for ribbon and you'll have six back by Tuesday." Lend 4, lend 2, or "That's bread money." | `loanFrom`, `capital`, green stock. |
| Mon 13 | Green is dead stock. She sells blue and red at the Place de Grève to men enrolling in the militia (near `LOC.hdv`). A tailor's journeyman sets up beside her and undercuts her: the petition's grievance in person. She reads Catherine's pawn ticket in the evening. | Stand by her and the journeyman moves on. Or call Angélique's women if `rel(angel) >= 2`. Advise her price: at 4 sous the market calls her a "little Raffin"; at 2 sous women gather round her stall (her gravity rises, the visible sign she has become someone). Ask her to see to Catherine at 15:00. | `price`, `sold`, standing, Catherine's ticket read. |
| Tue 14 | By her rule: at home with Catherine, or selling near the Place de la Bastille, then helping at the Hôtel-Dieu door in the evening. | If you are at the Bastille, she is in the crowd at the Place, a named NPC (outside the story mission's own crowd). If she is home and Catherine falls, she is the runner who finds you. | `where`, Catherine's fate. |

**Action.** Sunday dusk's pickpocket chase in the Palais-Royal is action beat A4.

Each night she has sold well, she puts up to 3 sous on the table (8 for the week at most). Marguerite says so in the morning: "Lucie put four sous on the table last night. Ribbon money, she says." A loan from Jean-Baptiste is repaid on Tuesday night only if she made a profit, and the repayment counts toward the 8-sou cap.

### The moral tests

- Lend her the household's bread money for a gamble that depends on which colour Paris chooses tomorrow, which nobody can know on Sunday.
- Her price. Two sous is the just price and a thin living; four is what the crowd will pay. The market is watching.
- Ask her to give up her best selling hours to sit with Catherine.

### Rumors

- "The Moreau girl sells cockades at two sous, cheaper than the ribbon shops." / "Good girl. Not like some."
- "Four sous for a bit of ribbon, the Moreau girl wants." / "A little Raffin in a bonnet."
- One-liner: "There's a girl at the Grève sewing cockades faster than they can pin them."

### Cold-entry lines

- Sat: "Madame Petit has no work for me. So I mend other people's shirts."
- Sun: "Look at them, tearing leaves off the chestnuts. Leaves wilt by supper."
- Mon: "Green yesterday, blue and red today. I've a basket of green ribbon nobody will touch."
- Tue: "Every man in the Faubourg wants a cockade before he goes up against those towers."

### Outcomes for the debrief (`out.lucie`)

`prospered`, `brokeEven` or `lost`; the price she kept; who she stayed with on Tuesday. Epilogue note: "On the 17th she sat up late sewing white in between the blue and the red."

## Character 4 · Jeanne and Antoine

A laundress and a soldier of the Gardes Françaises want to marry. The army and the law stand in the way, and the revolution is the one thing that might clear it. Their obstacle is an institution, not a rival or a secret.

**Who they are.** Jeanne, twenty, washes linen on a laundry boat moored below the Left Bank quay in the Faubourg Saint-Germain. Antoine Ferrand, twenty-four, is a fusilier in the Gardes Françaises, from Picardy, six years in Paris, who unloads barges on his days off. In April his company stood in the line at Réveillon's when the troops fired into the Faubourg. In early July he swore in a tavern that he would never fire on the Faubourg again, and was locked in the Abbaye for it.

**The law in their way.** A soldier needed his officers' leave to marry. A man under thirty also needed his parents' consent. Antoine's father has written from Picardy, and Jeanne cannot read the letter.

**Their bread.** Jeanne earns by the basket, and she has been sending half her bread to the Abbaye.

**Grounding.** The Gardes Françaises had deep Paris ties through marriages and off-duty work, and resented their colonel the Duc du Châtelet's harsh discipline. Desertions began on 27 June. On 12 July Gardes fired on the Royal-Allemand. Most of the rank and file went over on the 14th, served the guns at the Bastille, and are credited with preventing a massacre of the garrison after it surrendered. Their officers resigned on 15 July. On 21 July the King let 3,600 of them join the new Paris guard, and the regiment was disbanded on 31 August. French army practice required a soldier to get his commanding officer's permission to marry. The edict of 1556 required parental consent for men under thirty and women under twenty-five. Laundering on the Seine was women's work, and laundry boats were moored along the quays from the 17th century.

**Existing content.** Keep `gigGardes` (Saturday and Sunday; frees "Garde Antoine" and "Garde Lefèvre"), Jeanne's fixture at `LOC.depotLady`, and `G.flags.gardesFreed`. Add a work slot for Jeanne at a laundry boat on the Left Bank quay. Place it with the `bank()` helper from `setupFish` near x −150, plus a moored-boat prop.

### Their state and their own decisions

- `antoine`: `abbaye`, `hidden`, `withCompany`, `barracks`, `atBastille`, `wounded`, `safe`. `freedBy`: `jb` or `comrades`. `placet`, `letter` (`read`, `softened`), `sunday` (who the player backed), `monday` (`people` or `barracks`).
- **If the player does not free him** by Sunday 18:00, his comrades bring him out when the company goes over on Monday morning: `freedBy = 'comrades'`.
- **Sunday evening, if he is hidden,** he goes to join the Gardes firing on the Royal-Allemand, unless the player backed Jeanne and `rel(jeanne) >= 2`. Then he waits until Monday.
- **Monday,** a sergeant who has stayed loyal offers a pardon to men who return to barracks. Antoine's default is `people`, as most of the regiment chose. He takes `barracks` only if the player and Jeanne both urge it.
- **Tuesday,** if `people`, he is one of Hulin's gunners (rename one of `m.gd` in `bastilleMission`). He is wounded if `castRand('antoine-tue') < 0.25`; he is never killed.

### Their week

| Day | Without you | With you | Leaves behind |
| --- | --- | --- | --- |
| Fri 10 | Jeanne pays a public letter-writer 3 sous for a placet, a petition to the colonel for Antoine's release. It is refused on Saturday: "The colonel tears up placets." | Lucie's mended shirts bring you to the laundry boat. Jeanne's plan is lawful: write the placet for her (you can write), then carry it to the Gardes' sentry at the Abbaye. Refused all the same. | The lawful road closes. She turns to the Abbaye door on Saturday (the existing fixture). |
| Sat 11 | The father's letter arrives. She waits for Lucie to read it on Sunday. | At the Abbaye door she hands you the letter (a reading beat in the style of `LETTERS`). The father consents "if your captain allows, and you come home to Picardy when your time is served". Read it whole, or leave out Picardy. The jailbreak (`gigGardes`) is open, as now. | `letter`. Softened: the debrief notes that Jeanne never heard the last line. |
| Sun 12 | If he is still in the Abbaye, Jeanne goes to the Palais-Royal to beg for help, as Paris did for the Gardes on 30 June. | If you freed him, he slipped back from the Palais-Royal to Jeanne's boat on Saturday night and is hidden under wet sheets. At 11:00 two Gardes loyal to their officers search the quays. Jeanne stalls them while you lead Antoine off the boat and into the lanes (action beat A2). In the evening he wants to join the Gardes firing on the Germans and Jeanne begs him to stay. Back Jeanne or back Antoine. | `sunday`, `antoine`. |
| Mon 13 | Antoine is with his company at the Place de Grève, drilling new militiamen (name one of the existing Garde fixtures there). He turns down the pardon. Jeanne is furious and stays. | The loyal sergeant's offer: back to barracks, a pardon, and with it the captain's leave to marry, the only legal road Jeanne can see. Antoine will not take it. Urge barracks, urge the people, or stay out of it. Lucie sells cockades to his comrades. Antoine marches with the Saint-Lazare grain carts to Les Halles. | `monday`. |
| Tue 14 | `people`: Antoine serves Hulin's guns. After the surrender he helps shield the garrison: "We gave them our word." Jeanne waits behind the crowd at the Place. If he is wounded, he is at the Hôtel-Dieu that evening. `barracks`: he spends the 14th confined. | As you drag the cannon: "Moreau! Put your back into it!" At the Hôtel-Dieu, if he is wounded, Jeanne asks the Abbé to marry them tonight (see the Abbé). | Final state. |

**Action.** Sunday's escape from the boat is action beat A2; Monday's attempted arrest at the Grève is A5.

### The moral tests

- Break a soldier out of prison (a crime, and Heat), or trust a petition you suspect will fail.
- Read a letter whole when one line will hurt someone you like.
- Back the safe, lawful road (the pardon, the captain's leave, a marriage) or the dangerous right one (his comrades and the Faubourg).

### Rumors

- "There's a Garde hiding on the laundry boats, they say." / "Then nobody saw him. Understand?"
- "The Gardes have their cannon at the Grève." / "And a laundress shouting at one of them like his mother."
- One-liner: "Hulin's gunners shielded the Swiss after the surrender. Hard men to thank."

### Cold-entry lines

- Sat (Jeanne): "My Antoine is in there for saying he would not shoot us. They tore up my placet."
- Sun (Jeanne): "If the King wins this week, they shoot deserters. Do you understand me?"
- Mon (Antoine): "Back to barracks, he says, and all is forgiven. Forgiven for what?"
- Tue (Jeanne): "He's with the guns. Don't tell me where. I know where."

### Outcomes for the debrief (`out.jeanne`)

`safe`, `wounded` or `barracks`, and `freedBy`. Epilogue for `safe` or `wounded`: "On 21 July the King let the Gardes Françaises join the Paris guard. Antoine's company became paid guardsmen. Jeanne keeps his father's letter in her apron, waiting for a new captain to sign." For `barracks`: "Antoine spent the fourteenth confined to barracks. On the 15th his officers resigned. The pardon he waited for had no one left to sign it."

## Character 5 · The Abbé Vallée

A poor patriot priest finds the people's cause and his own Church on opposite sides of a convent gate. His story is about holding two loyalties when the crowd wants one.

**Who he is.** He exists already: a poor chaplain at Notre-Dame's side altars, a reader of every pamphlet, and a carrier of the curés' letter. Give him a past. Until 1786 he was vicaire at Sainte-Marguerite, the Faubourg's parish. He baptised Toinot, buried Catherine's husband and knew Jean-Baptiste's father. He was in the church in April when Réveillon spoke at the parish electoral assembly. He knows the words were twisted, and he buried two of the dead after the troops fired. Antoine confessed to him after Réveillon; the Abbé will never say so, and nothing in the game ever reveals it. It only shapes how he speaks to Jeanne.

**His bread.** A few sous a Mass, while the canons of the Chapter live on rents and tithes. He eats what the poor-box doesn't need.

**Grounding.** The parish clergy joined the Third Estate on 22 June (already in his dialogue). Réveillon spoke at the Sainte-Marguerite electoral assembly in April 1789. Saint-Lazare was a house of the Lazarists, Vincent de Paul's priests of the poor, and one of the few places allowed to store wheat before sale. It also held prisoners: Jefferson wrote on 17 July that the crowd "forced the prison of St. Lazare" and released them. Families could have a son confined by a lettre de cachet (Farge and Foucault), as with the count found in the Bastille. A marriage needed banns and the couple's own parish priest. The Te Deum of 15 July is already in the game. The Civil Constitution of the Clergy (1790) and its oath would split the clergy.

### His state and his own decisions

- `standing` (his parish gravity: old women and men round him on the parvis), `lazare` (`stayed`, `went`, `wentWithYou`), `father` (`shielded`, `roughed`), `stance` after Saint-Lazare, `catherine`, `blessing`.
- **Monday before dawn,** hearing of Saint-Lazare, he walks north (his default). Without the player he arrives after the gate is down, is jeered as a priest, and comes back with a torn sleeve: `stance = 'shaken'`.
- **Tuesday evening** he is at the Hôtel-Dieu (existing). If Catherine is brought in, he finds her a bed of her own. If she is at home, he promises to come at dawn.

### His week

| Day | Without you | With you | Leaves behind |
| --- | --- | --- | --- |
| Fri 10 | In the nave, as now. | A new optional line in `talkAbbe`: "I was in Sainte-Marguerite when Réveillon spoke. He said bread should be cheaper. By nightfall the Faubourg had heard that wages should be lower." A lesson in rumor, from someone who was there. | `rel +1` if asked about the Faubourg. |
| Sat 11 | The curés' letter and the poor-box bread go to someone else. | Existing `letterMission` (Friday to Sunday) and `almsMission`. Keeping a loaf already sets `almsKept`; also `rel −3`. | As now. |
| Sun 12 | After the Necker news he preaches at a side altar to a crowd that drifts in off the parvis. | In the nave after 14:00: listen (`passTime(20)`, `rel +1`, his standing +1). "Liberty is not a sin, my son. What men do with it may be." | `standing`. |
| Mon 13 | He walks to Saint-Lazare and arrives too late. Rumor among the young: "A calotin tried to stop us at Saint-Lazare." | Meet him in the nave before 8:00, or at the gate during `lazareMission` if he is there: "Take the grain to the Halle. But there are old men in that house, and a chapel." If he is with you, add one optional step after the gate breaks: a Lazarist father cornered in the courtyard. **Stand between** (`rel +3`, quiet Aura −2, your followers' zeal drops, rumor "the joiner protects priests") or **let them be** (he is shoved and humiliated, never killed; `rel −2`; the Abbé says nothing all evening). He adds: "There were boys locked in there at their fathers' request. The crowd let them out with the grain." | `lazare`, `father`, `stance`. The step resolves in under 30 seconds and never blocks the story mission. |
| Tue 14 | Existing morning warning, then the Hôtel-Dieu. | Existing `woundedMission`, plus the crossings: Catherine on the straw (if `hotelDieu`), Angélique's fish soup, and Jeanne asking him to marry her to a wounded Antoine tonight. | `blessing`, `catherine`. |

**Action.** "Stand between" at Saint-Lazare leads straight into action beat A6.

**Jeanne's request.** He refuses a marriage and gives a blessing instead: "Banns three Sundays, the curé of your own parish, his father's word, his captain's leave. I cannot make a marriage out of a hurry, my child. But I can bless you both, and I will." The player can press him. He does not bend; that is his integrity, and it is the law of the time.

### The moral test

Saint-Lazare. The grain is the people's by the moral economy and the house's by the King's licence. The old priests inside are neither hoarders nor heroes. Protecting one costs the player with the crowd; leaving him costs the Abbé's trust.

### Rumors

- "A calotin tried to stop us at Saint-Lazare." / "The Abbé from Notre-Dame? He gave us bread in May."
- "The Moreau joiner stood over a Lazarist in the courtyard." / "Priests' man, then." (cold with the young)
- One-liner: "The poor chaplain from Notre-Dame is at the Hôtel-Dieu with his sleeves rolled up."

### Cold-entry lines

- Sat: "You're Moreau's son. I buried your father. Sit, the canons won't miss a chair."
- Sun: "Necker gone. The bishops will sleep well tonight. I shall not."
- Mon (after Saint-Lazare): "The grain went to the market, as it should. Then they broke the chapel windows. Both are true."
- Tue: "Today the people will go to the Bastille, and some of them will not come back." (his existing line)

### Outcomes for the debrief (`out.abbe`)

`stance`, what happened at Saint-Lazare, and whether he gave the blessing. Epilogue: "On the 15th he sang the Te Deum at a side altar while the city's new leaders filled the choir. In 1791 he would be asked to swear an oath to a new constitution for the Church. The game does not say what he did."

## Action beats

Every side story gets at least one moment where the player has to sneak, steal, chase or fight. A kid following any thread meets action by Saturday night. All six use systems the game already has: lantern cones (`updCones`, `patrol()`), Strike, Rally (`RT.rallyHook`), Heat, escorts and chases. Friday stays quiet on purpose: it is the ordinary day the debrief's first question is about.

| # | When | Story | Kind | The player | If it goes wrong |
| --- | --- | --- | --- | --- | --- |
| A1 | Sat 21:00–23:30 | Catherine | Steal | Takes firewood from a wood merchant's yard on the quay, past a watchman's lantern | Heat 1, drops the wood; or pays 4 sous instead |
| A2 | Sun 11:00 | Jeanne and Antoine | Sneak escort | Leads Antoine off the laundry boat and into the lanes past a search patrol | Antoine is seen and bolts to his comrades early |
| A3 | Mon 15:00–18:00 | Angélique | Fight and rally | Holds her stall against basket thieves, or calms the crowd | Baskets lost; her standing falls |
| A4 | Sun 19:00–21:00 | Lucie | Chase | Runs down the pickpocket who took her basket of cockades in the Palais-Royal | He escapes into the galleries; her stock is gone |
| A5 | Mon 10:00–13:00 | Antoine | Fight and rally | Stops two loyal Gardes marching Antoine back to barracks | Antoine is taken: the `barracks` outcome |
| A6 | Mon, inside Saint-Lazare | The Abbé | Escort | Gets an old Lazarist father out through the garden gate | The crowd catches him: shoved, never killed |

### Rules for all action beats

- **Three new step types,** reusable by later batches:
  - `ST_.sneak({ to, escort, patrols, onSeen })`: reach `to`, with an escort NPC following if given, while cone patrols look for you. Keep within the existing 4-cone limit. Being seen calls `onSeen` (usually an alarm and a chase), never an instant failure.
  - `ST_.chase({ who, time, onCatch, onLose })`: a fleeing NPC a little slower than the player's sprint (about 8.6 against 9.4) who never tires. The player's breath (`P.st`) runs out, so cutting corners matters. Catching means getting within 1.6 m, or striking him.
  - `ST_.hold({ at, grabbers, time, rally })`: grabbers try to carry items away; Strike knocks a grabber down and he drops what he holds; `RT.rallyHook` brings helpers or calms the crowd.
- **The culprit rule.** An agent caught in the act, carrying stolen goods or laying hands on someone, gets `a.culprit = true`. In `playerStrike`, a culprit is knocked down without `hitCivilian`'s penalties: no Aura loss, no crime, no dispersal of the player's crowd. He drops what he holds, gets up and runs, and the flag clears. Striking anyone else costs exactly what it costs today. This is the only change to the strike rule.
- **Soldiers stay soldiers.** Striking a Garde in A5 goes through `hitSoldier` and Heat as now; Rally uses the existing call to the Gardes (`defectChance()`).
- **No killing, no blood.** People who are knocked down get up and leave.
- **Never a dead end.** Every action beat has an offstage result, and failing one never blocks the story or another character's thread.
- **Cast missions, not story missions,** so the story's priority rules still hold.

### A1 · Firewood for Catherine (Saturday night)

- **Why it's real.** Paris burned wood floated down from the Morvan, stacked in merchants' yards. The Île Louviers, just upstream of the Cité, was the city's woodpile. Every load also paid the tax at the barrières.
- **Trigger.** Saturday 18:00 to 22:00 at her door, if `rel >= 0`: "Not a stick to heat the pot, and the wood-merchant wants four sous a bundle." Pay 4 sous for a bundle, or "I'll find some."
- **Place.** A wood merchant's yard on the right-bank quay below the Bastille (about x 160, z 134; place it with `NAV.nearestFree`). Log stacks, a low fence, a watchman with a lantern walking the stacks (cone, range 11), and the Watch passing on the quay every few minutes (second cone).
- **Play.** After 21:00, sneak in, take an armful (`carry`, speed 4.2), and get it to her door. If seen, the watchman shouts "Au voleur!", `crime('theft')` adds Heat 1, and the player can drop the wood to run faster or be caught (the existing knockout and arrest).
- **Result.** Wood delivered, stolen or bought: `s.wood = 1`, `rel +2`. Hot soup cancels her next health loss, so firewood can keep her off the fountain floor on Tuesday. Rumor if stolen unseen: "Somebody left an armful of logs at old Catherine's door." Whenever the wood was stolen, seen or not, a second rumor starts at the quay next morning and spreads as usual: "The wood merchant docked his watchman a day's pay for the missing logs." / "Poor devil. He's got four children." Theft still pays, but someone the player never meets covers the loss. Caught: "The Moreau boy was taken at the woodpile."
- **Offstage.** She burns a broken chair leg. No benefit.
- **The test.** A merchant squeezed by the same tax, against 4 sous of bread money.

### A2 · Off the boat (Sunday 11:00)

- **Needs** the player to have freed Antoine. `gigGardes` ends with the freed Gardes at the Palais-Royal; that night Antoine slips back to Jeanne's boat ("Orléans's garden is full of police spies").
- **Trigger.** At 11:00 two Gardes loyal to their officers start searching the boats downstream. Jeanne: "They're three boats off. Take him up the steps and into the lanes. Now."
- **Play.** `ST_.sneak` with Antoine following (`a.escort`, speed 4.4), bent under a laundry basket, from the boat up the quay steps into the Faubourg Saint-Germain lanes, about 80 m, to the back door of Jeanne's friend's cabaret. One cone on the searchers on the quay, one on a sentry at the head of the steps. Narrow alleys break their sight lines.
- **Seen.** "Halte! You, with the basket!" Antoine drops the basket and runs. The soldiers chase; the player can Rally (they may lower their muskets) or break line of sight. Antoine is never recaptured: he outruns them over the Pont Royal and joins his comrades early (`antoine = 'withCompany'`), Jeanne `rel −1`, Heat +1.
- **Success.** He stays hidden until evening; Jeanne `rel +3`; Sunday evening's choice follows.
- **Offstage.** Jeanne bluffs the searchers. If `castRand('a2') < 0.7` they pass; otherwise he bolts as above.

### A3 · Hold the stall (Monday 15:00 to 18:00)

The three choices at Angélique's stall stay; each now opens a scene of about 45 seconds.

- **Stand with her.** Three apprentices grab baskets and become culprits. Strike a carrier and he drops the basket. Rally brings Angélique's stall women if her `standing >= 2` or `rel >= 2`: two to four women form a line at the stall, and a grabber who touches it drops his basket. Baskets saved: all 3 = `held`, standing +1; 1 or 2 = `held`, standing unchanged; none = `yielded`.
- **"The people's price!"** Nothing to fight. Angélique sells under protest, but one apprentice pockets a carp without paying. Optional: run him down (`ST_.chase`, 20 seconds) and the crowd approves: "He paid like the rest of us."
- **Broker a price.** A fury meter like de Launay's (reuse that code): Rally lowers it, and any grabber who makes a run must be stopped. Fury at 100 = the stall is looted, `yielded`.
- **Never strike a bystander.** They are neighbours; `hitCivilian` as now.
- **Why it's real.** Crowds distinguished a taxation at a fair price from pillage. The scene asks the player to hold that line with their own hands.

### A4 · The pickpocket (Sunday dusk, Palais-Royal)

- **Trigger.** Lucie sells green cockades in the Palais-Royal galleries from 19:00. Around 20:00 a pickpocket lifts her basket and runs into the arcades. If the player is within about 40 m: "Jean-Baptiste! My basket!"
- **Play.** `ST_.chase`, 40 seconds, through the garden and the galleries; the strollers slow both of you. The thief is a culprit: Strike him or catch him.
- **Result.** Saved: Lucie keeps her stock, `rel +2`, and the Palais-Royal hears that "a joiner ran down a pickpocket in the galleries". Lost: her stock and capital are gone, which changes what she can buy on Monday.
- **Offstage.** If `castRand('a4') < 0.5` the theft happens and the stock is lost.
- **Why it's real.** Before 1789 the Palais-Royal was a busy open-air mall of cafés, gaming rooms and pickpockets.

### A5 · The arrest at the Grève (Monday 10:00 to 13:00)

- **Trigger.** Antoine is with his company at the Place de Grève. The loyal sergeant who offered the pardon comes back with two Gardes to march him to barracks as a deserter.
- **Play.** The two soldiers flank Antoine. Rally calls on them to join the people (the existing `defectChance()`, raised by `gardesFreed` and by warm `rel(antoine)`). A second Rally within 10 seconds brings the militiamen posted at the Hôtel de Ville. Strike works through `hitSoldier`, with Heat as now. Or let it happen.
- **Result.** The soldiers back off or come over: Antoine stays with the people. If he is taken, the player can still catch the escort before it crosses the Pont Notre-Dame; otherwise `antoine = 'barracks'` and he sits out the 14th.
- **Offstage.** His comrades will not let him be taken if `castRand('a5') < 0.85`; otherwise `barracks`.
- **Invented,** against a real background: desertions from 27 June and a regiment split between its officers and the city.

### A6 · The back gate (Monday, inside Saint-Lazare)

- **Only if** the Abbé came with the player. Choosing "Stand between" leads straight into it.
- **Play.** Escort the old father (`a.escort`, slow at 2.6) across the courtyard to the garden gate while the crowd is busy at the granary. Two men search the courtyard (two cones). If seen, they block the way: Rally to talk them down (warm `rel(abbe)` helps), or let them take him (shoved and humiliated, never killed).
- **Limits.** At most 30 seconds; the story mission's own steps carry on afterwards, unchanged.

## Where the five lives cross

Every day has at least one meeting between two side stories. All three of Tuesday's crossings end at the Hôtel-Dieu door, which makes the Abbé's evening the place where the week's threads come together.

&#91;embedded content: crossing map · 5 side stories by 5 days, 9 meetings\]

Each crossing fires once. Wire them in this order after all five characters work on their own.

| # | When | Who | What happens | Fires only if | Without the player |
| --- | --- | --- | --- | --- | --- |
| 1 | Fri 8:00–18:00 | Catherine, Angélique | The Friday herring goes from godmother to goddaughter and back | The player took Catherine's message | A porter carries it |
| 2 | Fri morning | Lucie, Jeanne | Lucie's mended shirts bring the player to the laundry boat | — | Lucie walks them over after supper |
| 3 | Sat | Lucie, Jeanne | Antoine's father's letter needs a reader | The player did not read it | Lucie reads it on Sunday and, being Lucie, reads every line |
| 4 | Sun afternoon | Angélique, Lucie | Ribbon on credit | The player would not lend, and Catherine's Friday herring was not sold | Lucie spends her own 2 sous |
| 5 | Mon evening | Lucie, Catherine | Lucie reads the pawn ticket aloud; any skim comes out | The buckles were pawned and Lucie is home | — |
| 6 | Mon | Angélique, Antoine | A Garde marches the Saint-Lazare grain to her market | Antoine is with his company | Same, seen only in a rumor |
| 7 | Tue evening | Catherine, the Abbé | Catherine lies on straw among the Bastille's wounded; he finds her a bed | `out.catherine === 'hotelDieu'` | Same |
| 8 | Tue evening | Angélique, the Abbé | Fish soup for the wounded | She has met the Abbé or heard of the wounded | She salts the fish at the Halle |
| 9 | Tue evening | Jeanne, the Abbé | She asks him to marry her to a wounded Antoine; he gives a blessing | Antoine is wounded | Same answer, unseen |

Smaller ties live in dialogue only: Toinot carries Catherine's water when the player doesn't; the Abbé buried Catherine's husband and baptised Toinot; Lucie sells cockades to Antoine's comrades; Catherine will not look at a Garde because of Réveillon.

## Missing a core event

A player may choose a person over history. Staying with Catherine on Tuesday afternoon keeps them away from the Bastille, and the whole game must honour that choice. This is the only way a side story can pull the player out of a core event, and it happens only by an explicit choice whose sub-text says so.

### Which core events can be missed

| Core event | Can a side story take the player away? | How |
| --- | --- | --- |
| Bread every night | No new way | Going hungry is already the player's choice. |
| Necker's dismissal (Sun) | No | The news reaches them regardless: through the garden scene, or Toinot (`startInvite({ news: true })`). |
| Procession, barrière, Saint-Lazare, Invalides | Already optional | The existing invitations' "stay out" choice. Cast beats can compete with them; windows simply close offstage. |
| The Bastille (Tue) | Yes, new | The missed-Bastille path below. |

### The missed-Bastille path

1. A cast beat offers the choice, with the sub-text "If you stay with her, you will not be at the Bastille." It is offered only before `G.flags.atBastille`, and never during a story mission.
2. Choosing it sets `G.flags.missedBastille = '<beatId>'`.
3. `forcedBastille()` does nothing when `missedBastille` is set.
4. Lift the day-4 blocks on sleep and supper (search "Lucie will not let you") when `missedBastille` is set. Replace them with a quiet line: "Somewhere to the west, the guns have not stopped."
5. `bastilleFallsOffstage()` runs at 17:20 game time if `missedBastille` is set and the Bastille has not fallen. It sets `chains`, `fallen` and `bastilleDone`. The plumes in `eventPlumes` already show the smoke; add the distant tocsin and a cheer if the player is within about 420 m. `BARKS_WON` take over the street. `G.choice.launay` stays unset, so the debrief says "Was not there".
6. Toinot follows the crowd anyway. Resolve his fate offstage with the existing rule: wounded if `G.kid.k >= 3`. The epilogue's existing Toinot lines then read correctly.
7. Every "were you there" check must treat `missedBastille` as absent: `epilogue`, `playerProfile`, `summaryText` and `bastilleText`. These currently test `G.flags.fallen && !G.flags.lateBastille`, and `lateBastille` is never set. Replace it with `missedBastille`.
8. New wording in `bastilleText` and the epilogue: "The Bastille: you were not there. You were with Mère Catherine. Like most of Paris, you heard it fall." Name whichever character the beat belongs to.
9. The Hôtel-Dieu that evening (`woundedMission`) stays open, so a player who missed the fighting can still see its cost.

### What stays fixed

The Bastille still falls at the same hour, with the same dead, whether or not the player is there. A side story changes where the player stands, never what happens.

## Debrief, epilogue and history notes

The debrief is where hidden standing finally becomes visible, as a story told back, never as a score. Only characters the player met appear anywhere in it.

### Epilogue (the Wednesday card)

Add at most two lines, for the two met characters with the most `G.cast.log` entries, using the outcome text in each character's section. Example: "Mère Catherine is home and cannot get out of bed. Lucie sits with her in the mornings now."

### Debrief: new section "People of your quarter"

Insert it in `showDebrief` between "What really happened" and "What this game changed". For each met character:

1. A short paragraph of what happened to them this week, built from `out[id]` and the log. Write it as a neighbour telling it ("She held her price on Monday, and the apprentices went away."), never as stats.
2. One line on how things stood between them and Jean-Baptiste at the end, in words: "She will not look at you in the street." Map `rel` to five phrasings per character; never print the number.
3. One line, "What was real", from the table below.

| Character | What was real |
| --- | --- |
| Mère Catherine | Most of Paris was not at the Bastille. The old and the sick depended on neighbours, the parish and the Hôtel-Dieu, three and four to a bed. |
| Mère Angélique | The dames de la Halle enforced "just prices" and had a public voice; in October they led the march to Versailles. |
| Lucie | Working women petitioned the King in January 1789 for schooling and to keep men out of the needle trades. The cockade went from green to blue and red in a day. |
| Jeanne and Antoine | Soldiers needed their officers' leave to marry. The Gardes Françaises went over to the people, and on 21 July the King let them join the Paris guard. |
| The Abbé Vallée | Saint-Lazare's grain went to the market and its prisoners were freed. Many poor priests backed the Third Estate; the oath of 1790 would divide them. |

### Debrief: "What this game changed"

Add one bullet: "Mère Catherine, Mère Angélique, Lucie, Jeanne, Antoine and the Abbé Vallée are invented, and so are their meetings. The institutions around them are real: the market women's privileges, the Mont-de-Piété, the army's rules on marriage, the Lazarists' licensed granary and the Hôtel-Dieu."

### Copied summary (`summaryText`)

Add a "PEOPLE OF MY QUARTER" block after "MY RECORD": one line per met character, the same outcome sentence. Teachers read this, so keep it short and factual.

### Discussion questions

Leave the three questions alone. When the player met three or more characters, add a fourth, numbered 4 and included in the copied summary: "Choose one person from your quarter. What did 14 July change for them, and what did it leave the same?"

The teacher card (`showTeacher`) promises "three discussion questions"; change it to "three or four".

## Build order and playtest scenarios

Build the engine before any character, and finish one character fully before starting the next. Work in four chunks with hard stops. At each checkpoint, summarise what changed (functions added or touched, new state in `G.cast`), list exactly what to playtest, and end your turn. Do not start the next chunk until I reply "go".

- **Checkpoint 1, after step 2:** the engine with no characters. The game must play exactly as before.
- **Checkpoint 2, after step 5:** Catherine, Lucie and Angélique.
- **Checkpoint 3, after step 7:** Jeanne and Antoine, and the Abbé.
- **Checkpoint 4, after step 10:** crossings, the missed-Bastille path and the debrief. Then run step 11.

Keep this brief in the repo (for example `docs/cast-batch-1.md`) and re-read the sections for each chunk before starting it. Long sessions lose detail.

### Build order

1. **Groundwork.** `G.cast`, `castNew`, `castInit`, `castRand`; `advanceClock()` replacing the bare clock moves in `updateClock` and `passTime`; `castTick`; `castDayEnd`; `jumpDay` support. Rename the letter's soldier to Joseph. No characters yet: the game must play exactly as before.
2. **Showing standing.** `castRel` with one-hop propagation, presence reactions, clusters, the rumor engine with district reach, morning and night lines, ledger promises. Also the three action step types (ST\_.sneak, ST\_.chase, ST\_.hold) and the culprit rule. Test with one throwaway rumor and one throwaway chase, then delete them. Build each character's action beat in that character's step.
3. **Mère Catherine.** Smallest footprint, on the home stair.
4. **Lucie.** Home, then the Palais-Royal and the Grève.
5. **Mère Angélique.** Merge with the fish stall and the wagon.
6. **Jeanne and Antoine.** Extend `gigGardes`; add the laundry boat.
7. **The Abbé Vallée.** Extend the nave, `lazareMission` and `woundedMission`.
8. **Crossings.** Wire each one from the crossing table, in order.
9. **The missed-Bastille path.**
10. **Debrief and epilogue.**
11. **The playtests below,** then a full read of every new line of dialogue for tone, length and anachronism.

### Playtests

| Scenario | How to run it | Must see |
| --- | --- | --- |
| Ignore everyone | Play the main story only; never talk to the five | No cast prompt blocks, delays or forces anything. Bread, prices and story beats are identical to today. Frame rate unchanged. The debrief shows no "People of your quarter". |
| Friday and Tuesday only | Meet Catherine and Lucie on Friday; avoid all five on Saturday to Monday; find them on Tuesday | Each Tuesday first line explains the situation cold. Offstage outcomes are consistent with Friday's choices. |
| Follow everyone closely | Engage every beat all five days | Every crossing fires once. No contradictions between rumors and what the player saw. No more than one cast rumor in four gossip exchanges. Money caps hold. |
| Miss the Bastille | Take Toinot to Sunday's procession so Catherine fetches her own water once; on Tuesday be in the Faubourg at 14:00 and choose to stay | No forced march; sleep and supper allowed; the Bastille falls offstage at 17:20 with distant sound and smoke; Toinot resolved by the existing rule; epilogue, `bastilleText`, `playerProfile` and `summaryText` all say you were not there; the Hôtel-Dieu is open. |
| Mean player | Sell the herring, skim the buckles, keep Lucie's 4 sous, side against Angélique, leave the Lazarist | Cold reactions and bad rumors appear, never a number. Nothing locks the main story. The debrief tells it straight, without moralising. |
| Save and reload | Copy a save code mid-beat (Monday 15:30 at Angélique's stall), reload | State restored. Seeded decisions identical (Antoine's wound, Lucie's stock). |
| Old save code | Load a code made before this change | Loads; `castInit` fills the cast; play continues. |
| Day codes | `###day4` and `###day5` | Skipped days resolve offstage with defaults; characters' first lines match. |
| Low-end hardware | Low graphics, Les Halles at noon on Monday | Clusters cap at 2; no frame drop beyond today's. |
| Touch | Play a full Monday on a phone | No new buttons; choices are readable on the dialogue card. |

**Action pass.** Play each action beat twice, once failing and once succeeding. Striking a culprit costs nothing; striking anyone else costs what it costs today. A failed beat never blocks the story, and its offstage result matches the rumor that follows it.

## Adding the next five

When this batch works, every later character is a `CAST` entry, a set of `CAST_BEATS` and dialogue. If a new character needs engine code, add it to the runner so the whole cast gains it, never as a one-off.

### Checklist for each new character

- [ ] Who they are, their bread, what they know of the week, in under 120 words
- [ ] At least one real source for their trade, institution or situation
- [ ] State and default decisions, so they live the week without the player
- [ ] A beat for each day they appear, each with an `offstage` outcome
- [ ] A cold-entry line for each day after their first
- [ ] One moral test with a real cost and no free right answer
- [ ] At least two crossings with existing characters
- [ ] Three or more rumors, with the district each starts in
- [ ] Outcome keys, debrief sentences and a "What was real" line
- [ ] The not-soap test: the obstacle is material or institutional; no secrets, villains or deaths among the cast; people meet through work, neighbours, the parish or godparents
- [ ] The main-story test: no bread, no writes to story flags, money caps respected
- [ ] Fixtures only; cluster within the cap

### Coverage so far

Each new character should fill a gap here.

| Who | Bread and money | Rent and credit | Law and permission | Army | News and rumor | Faith | Symbols |
| --- | --- | --- | --- | --- | --- | --- | --- |
| The old (Catherine) | yes | yes |  |  | yes |  |  |
| Women traders (Angélique) | yes | yes |  |  |  |  |  |
| Young women's work (Lucie) | yes |  | yes |  | yes |  | yes |
| Soldiers (Antoine) |  |  | yes | yes |  |  |  |
| Clergy (the Abbé) |  |  | yes |  | yes | yes |  |
| Migrants |  |  |  |  |  |  |  |
| The comfortable |  |  |  |  |  |  |  |
| The King's officials |  |  |  |  |  |  |  |

### Seeds for batch two

- **Raffin's son.** The gouging baker had his son confined at Saint-Lazare by a family lettre de cachet, to stop a marriage that would cost the bakery a flour-dealer's daughter. The crowd frees him on 13 July. (Farge and Foucault; Kérien.)
- **The Auvergnat water-carrier** who serves Catherine: migrant labour, the water trade, a living that disappears when the fountains are mobbed.
- **Monsieur Picard, the principal tenant,** squeezed between his landlord and tenants who cannot pay the July quarter.
- **A clerk of the Farmers-General** at the Barrière du Trône who loses his post the night it burns.
- **A bookseller who keeps a journal,** modelled on Hardy: the player can read his entries for each day, which mix what he saw with what he heard.
- **The wife of a Swiss soldier** in the camp on the Champ de Mars: a foreigner's week in a city that hates her husband's coat.

## Sources

The historical claims in this brief rest on these. Pages marked "read" were opened in full for this brief; the rest were checked in search results and are worth opening before you write the debrief text.

### Read in full

- [Petition of Women of the Third Estate to the King, 1 January 1789](https://revolution.chnm.org/d/472): men barred from the needle trades; free schools. (Lucie)
- [French Guards Regiment](https://en.wikipedia.org/wiki/French_Guards_Regiment): Paris ties, du Châtelet, desertions from 27 June, 12 and 14 July, officers' resignation on 15 July, the 21 July letter, disbandment on 31 August. (Antoine)
- [Saint-Lazare, a prison during the Revolution](https://parcoursrevolution.paris.fr/en/points-of-interest/119-a-prison-during-the-revolution): licensed to store wheat; opened on the night of 12 to 13 July. (The Abbé, Angélique)

### Checked in search results

- [Thomas Jefferson to Richard Price, 17 July 1789](https://founders.archives.gov/documents/Jefferson/01-15-02-0272): the prison of Saint-Lazare forced and its prisoners released.
- [The Réveillon Riot, 28 April 1789](https://www.revolution.chnm.org/d/377) and [Réveillon riots](https://en.wikipedia.org/wiki/R%C3%A9veillon_riots): the Sainte-Marguerite assembly, the misreported remark, the shooting.
- [Cockade of France](https://en.wikipedia.org/wiki/Cockade_of_France): green on 12 July, blue and red on 13 July, white added within days.
- [The story behind the Parisian water carrier](https://daily.jstor.org/the-story-behind-the-parisian-water-carrier) (JSTOR Daily): most water-carriers were Auvergnats.
- [Women and the French Army at Carillon](https://www.fortticonderoga.org/wp-content/uploads/2024/01/Women-and-the-French-Army-at-Carillon.pdf) (Fort Ticonderoga): soldiers needed their commanding officer's permission to marry.
- [Edict of February 1556 on parental consent](https://www.rfgenealogie.com/file/6932) (RFGénéalogie): men under 30, women under 25.
- [Disorderly Families](https://muse.jhu.edu/book/49468) (Farge and Foucault): families' requests for lettres de cachet.
- [Kérien, *Pour l'honneur des familles* (2023), reviewed in La Vie des idées](https://laviedesidees.fr/Par-ordre-du-roi): family confinements in Paris.
- [Katie Jarvis, "Occupying the Marketplace"](https://www.sciencegate.app/document/10.1093/oso/9780190917111.003.0004), from *Politics in the Marketplace* (Oxford, 2019): the dames de la Halle.
- [Bastien and Mazeau, "Faire peuple"](https://doi.org/10.7202/1055652ar) (Études françaises, 2018): Hardy's and Duquesnoy's journals of 1789.

### Books behind the characters

- Louis-Sébastien Mercier, *Tableau de Paris* (1781–1788): water-carriers, fishwives, laundresses, the Hôtel-Dieu.
- Siméon-Prosper Hardy, *Mes loisirs*: a bookseller's day-by-day journal of Paris, including July 1789.
- Dominique Godineau, *The Women of Paris and Their French Revolution*.
- David Garrioch, *Neighbourhood and Community in Paris, 1740–1790*.
- Steven Kaplan, *The Bakers of Paris and the Bread Question* and *The Famine Plot Persuasion in Eighteenth-Century France*.
- George Rudé, *The Crowd in the French Revolution*; Jacques Godechot, *The Taking of the Bastille*.
- Jean Chagniot, *Paris et l'armée au XVIIIe siècle* (1985): the Gardes Françaises in the city.
- E. P. Thompson, "The Moral Economy of the English Crowd in the Eighteenth Century".

### Invented, and flagged as invented in the debrief

The five characters and their names; Picard the principal tenant; Madame Petit's shop; the Mont-de-Piété's opening hours and the 24-sou loan; the quay search on Sunday; the loyal sergeant's pardon; the Abbé's years at Sainte-Marguerite and Antoine's confession.
