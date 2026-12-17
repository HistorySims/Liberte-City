# Liberté City: who counts as the nation (Claude Code prompt, batch 3)

Dec 16, 2026 · @Tim

## Task and rules

Add street encounters, two characters and four district anchors to Liberté City. The characters are Lucien Sénac, a free man of colour from Saint-Domingue, and Konrad Hartmann, a German journeyman at Dubois’s workshop. The anchors are the Gardes Françaises barracks, the Champ de Mars camp, a boulevard theatre and a guinguette outside the toll wall. One question ties the batch together: in a week when Paris calls itself “the Nation”, who gets counted in it?

Rules:

- **Show, don’t tell.** No new bars, meters or tutorial pop-ups. Characters carry the history in their own lines.
- **No new systems.** Use batch one’s `CAST` / `CAST_BEATS` shapes, `ST_.sneak`, `castRel`, `castRumor` and the debrief. The only new code is the follower in the shared escort section.
- **Gating rule.** Batch three never changes batch-one or batch-two state unless the player took part in a batch-three beat. A player who ignores both characters gets the same game as before.
- **Not informer targets.** Add both names to `NAMES` so typing them matches correctly, but exclude both from batch two’s dynamic target. Typing either name to Vasseur gets: “Him? Nobody pays me for him.” No Heat, no lead.
- **Pins.** Pin only the first meeting with each character, and anchor jobs while they are hiring. Don’t pin later beats.
- **Anchors never out-pay the main jobs** and never run during a batch-one or batch-two core beat. Each one leads back into an existing story.
- **Real names stay out.** Ogé, Raimond and Besenval appear only in the debrief and history cards, never as walking characters.

## Read these first

Read each hook before writing code. Line numbers are approximate; search by name.

| Hook | Where | Used for |
| --- | --- | --- |
| `CAST`, `CAST_BEATS`, `castRel`, `castRumor`, `castDayEnd` | batch-one cast system | Both characters and their beats |
| `ST_.sneak`, sight cones, culprit rule | batch-one step types | The escort sneak |
| `ENCOUNTERS`, `updEncounters`, the Watch/livret encounter | street encounters part 1 | Lucien’s introduction; militia checks from Monday |
| `NAMES`, target lock | batch two | Name matching; excluding both characters from targets |
| `LOC`, `districtAt` (\~3661, 3932–3942) | game file | Placing lodgings and anchors |
| `spawnCrowd`, `POP.target` (\~3358) | game file | Spy-hunting crowds; anchor crowds |
| `mkSol` | game file | Swiss and hussar sentries at the camp |
| `G.gigs`, `gigDone`, `PRESS_PAY` | game file | Anchor pay and daily caps |
| Dubois’s workshop | existing `LOC` entry | Konrad’s bench |
| Palais-Royal, Café de Foy | existing Palais-Royal content | Lucien’s workplace |
| Hurdy-gurdy boy, Saint-Honoré (−205, 12) | hurdy-gurdy prompt | Keep Lucien’s lodging clear of this spot |
| Royal-Allemand charge, Sunday 12 July | existing Sunday events | Starts Konrad’s beat |
| `bastilleFallsOffstage()` | batch one | Konrad’s Bastille line still fires offstage |

## Shared piece: the escort sneak

Both characters use one new step type, `ST_.escort`. It is `ST_.sneak` with a follower NPC added, and the follower is the one who must stay unseen.

**Follower movement: a breadcrumb trail, not pathfinding.**

- Record the player’s position every 0.25 s into a ring buffer of about 40 points.
- The follower walks the trail about 2 s behind, at the player’s speed, capped at running speed.
- If the player sprints far ahead (more than 25 m), the follower stops at the last point and crouches: “Wait! Not so fast.”
- If the player goes somewhere the follower can’t (a climb, a roof), the follower waits at the bottom. Nothing teleports.
- The follower always crouches while the player crouches.

**Detection.** Run the existing sight-cone test on the follower as well as the player.

- The player is seen: the normal sneak result, with Heat as today.
- The follower is seen: the beat’s own failure line plays. The player gets no Heat; the follower pays. That asymmetry is the point.

**Speech.** One short line at the start, one if the player gets far ahead, one at a close call (a cone passes within 1 m), and one at the end. No running chatter.

**Ending.** The step succeeds when the follower reaches the goal radius (4 m). If the player quits or the time window closes, the beat resolves as a failure offstage.

**Mobile.** No new controls. The follower copies whatever the player does.

## Lucien Sénac, the waiter from Saint-Domingue

Lucien is about 24, born free in Cap-Français. He came to Paris at 17 to learn a trade and stayed past the date on his permit. He waits tables at the Café de Foy in the Palais-Royal and lodges in Saint-Honoré, about (−190, 30). Check that spot is clear of the hurdy-gurdy boy at (−205, 12).

**Look.** Long white café apron under a short blue coat, round hat, a towel over one shoulder. No other NPC wears the apron outside the café, so he’s easy to pick out on the street at night.

**What he wants.** To be left alone on the walk home, and to find out whether the speeches he serves coffee to include him.

```js
CAST.lucien = { name:'Lucien Sénac', net:'palais', allies:[], init:0,
  slots:[ {day:[0,1], from:12, to:20, at:'cafeDeFoy'},
          {day:[0,1], from:21, to:23.5, at:'route_lucien'},
          {day:[2,3,4], from:12, to:20, at:'cafeDeFoy'} ],
  gravity:0, perk:null };
NAMES.first.push('lucien'); NAMES.last.push('senac','sénac');
```

### Beats

| Beat | When | Where | What happens |
| --- | --- | --- | --- |
| L1 Meeting | Fri–Sat 12:00–20:00 (pinned) | Café de Foy | He serves the player. Sets up the Watch problem. |
| L2 Walk home | Fri or Sat 21:00–23:30 | Palais-Royal → his lodging | Escort sneak past one Watch checkpoint. Saturday is the second chance. |
| L3 New hat | Mon 18:00–21:00 | Militia post near the Palais-Royal | Only if L2 succeeded. A militia corporal stops him anyway. |
| L4 After | Tue after the Bastille | Café de Foy | One line; feeds the debrief. |

**L1 lines.**

- Pouring: “Every cup I pour comes from my island. Sugar, coffee. They talk about chains over it all evening.”
- On the Watch: “Every night the same sergeant. You, he’d wave on. From me he wants the King’s paper that says I’m allowed in France at all.”
- If the player has already slipped a Watch check that week: “That was you on the rue Saint-Honoré? Show me how. Tonight.” (Skip straight to the L2 offer.)

**L2 escort.** Start at the Palais-Royal gate at 21:00 or later. One Watch checkpoint (two `mkSol('guet')` with lantern cones) sits on the rue Saint-Honoré near (−170, 20), plus one roaming patrol. Goal: his lodging door.

- Success: “Like smoke. Again tomorrow?” `castRel('lucien', +2)`, Aura +2, rumour in Palais-Royal and Saint-Honoré: “A joiner walks the Watch like a ghost.”
- Failure: the sergeant stops him. “Name. Paper. And what is a man like you doing out at this hour?” Lucien is marched off. Next day at the café: “They kept me till dawn. I’ve had worse nights.” No rel loss; Saturday stays open if Friday failed.

**L3 New hat.** Monday evening the Watch is gone and the militia holds the streets. Lucien wears the new cockade. A militia corporal (the encounters-part-1 militia check) stops him, not the player.

- Lucien, quietly: “New hat. Same question.”
- The player can vouch: “He serves half the Palais-Royal. Everyone knows him.” Works at Aura 3 or more; otherwise the corporal looks over Lucien’s papers slowly and lets him go.
- If Lucien joined the militia (always true in this build): “I signed up this morning. I wanted to see if they’d take me. They did. He still stopped me.”

**L4 After.** Tuesday, if L2 succeeded: “They’re saying all men are born free now. I’ll wait and see what they mean by men.” (The Declaration isn’t written until 26 August; he’s quoting the talk in the café, not a law.)

## Konrad Hartmann, the German journeyman

Konrad is about 45, from the Palatinate. He has worked at Dubois’s bench for 22 years and never become a master, because the guild charges outsiders more. His wife Madeleine is Parisian, and his children were born in the Faubourg. The shop calls him Conrad.

**Look.** Leather apron, grey queue, spectacles pushed up on his forehead, a short clay pipe. The spectacles make him easy to spot in a crowd.

**What he wants.** To stay what he’s been for 22 years, a man of the Faubourg. Sunday night takes that away from him.

```js
CAST.konrad = { name:'Konrad Hartmann', net:'dubois', allies:['dubois'], init:1,
  slots:[ {day:[0,1,3,4], from:7, to:18, at:'duboisBench'},
          {day:[2], from:20.5, to:24, at:'hiding_konrad'} ],
  gravity:0, perk:null };
NAMES.first.push('konrad','conrad'); NAMES.last.push('hartmann');
```

`init:1` because he already works beside the player. `castRel('dubois', …)` hops to him through `allies`, as with any ally.

### Beats

| Beat | When | Where | What happens |
| --- | --- | --- | --- |
| K1 At the bench | Fri–Sat, during workshop shifts | Dubois’s workshop | Ambient lines while the player works. No pin needed. |
| K2 Get me home | Sun 20:30–24:00 | From a doorway near the Palais-Royal to the Faubourg | Long escort sneak past spy-hunting crowds. |
| K3 “L’Allemand” | Mon 7:00–12:00 | Street outside the workshop | A neighbour turns on him. The player chooses. |
| K4 German on the walls | Tue at the Bastille | The siege | One line, and a small act after the surrender. |

**K1 lines** (one per shift, in order):

- “Twenty-two years at this bench. A master’s fee for a man from outside Paris? I’d have to live to a hundred.”
- “Half the good cabinetmakers in this street came from over the Rhine. Nobody minded. We made the Queen’s furniture.”
- Saturday, about the troops: “They’ve brought in the Royal-Allemand. Germans, they call them. Half are from Alsace. Lorraine. French as you.”

**K2 Get me home.** On Sunday afternoon Konrad went to the Palais-Royal to hear the news about Necker, like half of Paris. After the Royal-Allemand charge, crowds start hunting “Germans” and “spies”.

- **The hook.** At 20:30 Toinot runs to the player through the existing `INVITES` runner: “Madame Hartmann’s looking for you. Conrad never came home.” If the player is in the Faubourg, Madeleine finds them herself: “They’re beating Germans in the street. He talks like one.” This pin is allowed because it’s the first time the player sees the beat.
- **Timing.** Never fire the hook while the player is in batch two’s Sunday 19:00 Babet scene. Queue it until that scene ends.
- **Finding him.** He’s crouched in a doorway on the rue Saint-Honoré, about (−150, 10). “Get me home. Don’t let me talk. One word and they’ll know.”
- **The route.** About 3 km of night city. Two or three spy-hunting crowds roam the main streets (`spawnCrowd`, tagged `hunt`, torches as sight cones). Side streets are quiet. The player picks the path.
- **Caught by a crowd.** This is a stop, not an instant fail. The crowd’s leader: “Who’s this? Make him talk.” The player speaks for him: “Twenty-two years at Dubois’s bench in the Faubourg. Ask anyone.” Aura 3 or more: the crowd lets them pass. Lower: Konrad is shoved and beaten and runs off into the dark (failure).
- **The gates are the Faubourg.** When `districtAt` returns the Faubourg Saint-Antoine, two neighbours call out “Eh, Conrad!” Any following crowd loses interest and despawns within 30 m. Konrad, catching his breath: “A mile back I was a German. Here I’m Conrad.”
- **Success:** `castRel('konrad', +2)`, Aura +2, rumour in the Faubourg: “Moreau walked old Conrad home through the hunters.”
- **Failure or skipped:** Monday he’s at the bench with a bruised face and says nothing. Dubois: “Leave it.”

**K3 “L’Allemand”.** Monday morning a neighbour (the existing “man of the district” NPC) shouts at Konrad in the street: “L’Allemand! Your cousins rode us down yesterday.”

- Konrad: “Twenty-two years. Yesterday I found out I’m a German.”
- Stand up for him: “He’s been here longer than you have.” Aura +1, `castRel('konrad', +1)`, the neighbour backs off.
- Say nothing: Konrad goes back inside. No penalty, but no K4 line.
- Later Monday, the district committee is enrolling militia. A clerk hesitates over Konrad’s accent. Dubois: “I’ll answer for him.” Konrad gets a cockade. Show it; don’t comment.

**K4 German on the walls.** If `G.cast.rel.konrad >= 2` and he’s in the siege crowd:

- During the siege: “They’re shouting in German up there. Swiss boys. Paid to stand there, like I was paid to plane boards.”
- After the surrender, as the garrison is marched out: Konrad speaks to a Swiss prisoner in German and gives him water from his flask. No choice and no reward, only something the player sees.
- Offstage version (`bastilleFallsOffstage()`): that evening at the bench, “I heard them up there. Same words my mother used.”

## Street encounters

Seven small, repeatable encounters fill the walk between stories, the game’s equivalent of cutting grass and fighting the odd skeleton in Zelda. Each lasts under a minute, uses one of the game’s main moves (Carry, Strike, Rally, Sneak, chase, talk), and happens most often in the empty districts. The point is to make crossing Paris worth doing.

The seven: **the stuck cart**, **tearing down posters** (an upgrade of what exists), **the pickpocket**, **the recruiters**, **the Watch asking for your *livret***, **the drunk** and **street dice**.

**Rules**

- **Small stakes.** At most 2 sous or 3 Aura from any one encounter, and at most 1 Heat. Nothing that can end a day or a story.
- **Never during a mission,** a favour, a cast beat, an escort, an interior, or the first two minutes of a day. One encounter at a time.
- **Short.** Each costs at most 10 game minutes (`passTime`).
- **Batch-one rules hold:** the culprit rule, no killing and no blood, people knocked down get up and leave, soldiers stay soldiers (`hitSoldier`, Heat).
- **Show, don’t tell.** No new HUD. Toasts only for physical events (“Your purse feels lighter”).
- **Reuse what exists:** `tearPoster` and `POSTERS` (\~4513), the neighbours’ favours (`pickFavour`, `startFavour`, `favourDone`, \~4524), the Watch hassle favour, the recruiting sergeant on the Quai de la Ferraille (`RECRUIT`, \~6509), batch one’s chase step and culprit rule, `mkSol('guet', …)`, `spawnCrowd`.
- **Performance:** at most 3 encounter NPCs at once, removed when the encounter ends or the player is 60 m away.

### The encounter system

One small director, `updEncounters(dt)`, throttled to 3–4 times a second, picks and starts encounters. Write each encounter as an entry in an `ENCOUNTERS` table so later batches can add more.

```js
const ENCOUNTERS = [{
  id: 'cart', cap: 3,                                  // per day, counted in G.gigs.enc_cart
  when: () => hour() >= 7 && hour() < 19,             // time and day rules
  where: d => true,                                    // district test, d = districtAt(P.x, P.z)
  start: () => { /* spawn, then talk() / startMission({ id: 'enc', ... }) */ }
}];
```

**Pacing**

- **The clock only runs while the player walks or rides outdoors** with nothing else happening. Standing still, talking or working doesn’t count.
- **Quiet districts:** one encounter about every 30 real seconds of walking. Quiet means the Marais, Old Paris, Saint-Honoré, the Louvre, the Quays, the Tuileries, Place Louis XV, the Champs-Élysées, the Faubourg Saint-Germain, the Invalides, the Northern Faubourgs and the Boulevards.
- **Busy districts** (the Faubourg Saint-Antoine, Les Halles, the Palais-Royal, the Place de Grève, the Bastille): about every 80 seconds, so story scenes stand out.
- Randomize each wait by ±30%. After an encounter, wait at least 20 seconds before the next.
- **Variety:** never the same encounter twice in a row; skip any kind that has reached its daily cap. If nothing fits, wait.
- Daily counts live in `G.gigs`, which already resets each morning, so nothing new is saved and old save codes load.

**Placement.** Spawn encounter NPCs 15–25 m ahead of the player on his line of travel, out of view if possible, with `NAV.nearestFree`, so they look like part of the street he’s walking into, not something that appeared beside him.

**Other batch-three ties.** Lucien’s first meeting can follow the player slipping a Watch check (encounter 5). Konrad’s Sunday spy-hunting crowds are not encounters; they belong to his beat.

### The seven encounters

| Encounter | Move practised | When | Daily cap | Reward or cost |
| --- | --- | --- | --- | --- |
| The stuck cart | Carry, Rally | 7:00–19:00, every day | 3 | 1 sou, or a ride |
| Tearing down posters | Use, with a good animation | Always | 4 with Aura, then for fun | +2 Aura, risk of Heat (as now) |
| The pickpocket | Chase, Strike | 9:00–20:00, in crowds | 2 | Lose 1 sou, or get it back plus 1 |
| The recruiters | Talk, run | Fri–Sun, 9:00–20:00 | 2 | +2 Aura for getting away |
| The Watch and the *livret* | Sneak | 21:00–5:00 | 1 a night | 10 minutes, or 2 sous if you’re wanted |
| The drunk | Strike, Rally, Talk | Evenings; all of Monday | 2 | +1 to +3 Aura |
| Street dice | None: pure chance | 12:00–22:00 | 3 rounds (shared with the guinguette) | Win or lose 1–2 sous |

#### 1 · The stuck cart

- **The scene.** A carter’s two-wheeled cart sits tipped with one wheel in the gutter down the middle of the street, a sack or two spilled. The carter, at the back: “Hup! Hup! Ah, it won’t come. Lend a shoulder, friend?”
- **Pushing.** Stand at the back and hold Use. The carter calls “Hup!” every 1.5 seconds; press Strike on each call to heave. Three good heaves and the wheel rolls free with a splash of mud (`FX`). A miss just waits for the next call.
- **Rally.** With two or more followers or bystanders rallied within 6 m, one heave is enough: they put their shoulders to it too.
- **Reward.** The carter offers 1 sou, or a ride: “Hop on, I’m going to \[nearest of Les Halles, the Grève, the Faubourg\].” A ride carries the player along the cart’s route, sitting on the sacks, at cart speed, getting off when he moves.
- Build it as a new favour type, `cart`, in the existing favours so it shares their cap and their `favourDone`, but let the director start it, not just a waving neighbour.

#### 2 · Tearing down posters

This already works (`tearPoster`). Make it feel like slashing grass:

- **The animation.** Hold Use for about half a second: Jean-Baptiste reaches up, grips a corner and rips. The notice comes away in two or three strips with a tearing sound, and the strips flutter down and drift along the cobbles for a minute. A ragged stub stays on the wall (it already does).
- **A run of them.** Tearing three on one street within 30 seconds gets a small cheer from bystanders (`SFX.cheer`, low) and a “Ha! Paper kings!” line, so it’s worth doing in a row.
- **More of them on the quiet streets.** Posters are placed on about 30% of façades today. In the quiet districts, raise that to about 50%.
- Keep everything else as it is: the Aura for the first four each day, the soldier who sees you and the Heat until Monday.

#### 3 · The pickpocket

- **Where.** Only where there are 8 or more civilians within 15 m: crowds round criers, queues, markets. Most often in the Palais-Royal.
- **The bump.** A boy brushes past. If the player has 2 sous or more: “Your purse feels lighter.” (−1 sou.) The boy is already running: a `culprit`, using batch one’s chase step for 30 seconds.
- **Caught** (within 1.6 m, or Strike): he drops your sou and another he took from someone else: +1. “Here! Take it! Don’t call the Watch!” **Lost:** the sou is gone.
- Never on a player with fewer than 2 sous: the game shouldn’t take his last coin.

#### 4 · The recruiters

- **Where.** On the quays, the Grève, Old Paris and Les Halles, Friday to Sunday, while the sergeant on the Quai de la Ferraille is out (`recruitHere()`).
- **The scene.** Two recruiters, one with a drum and one with a bottle: “A fine strong lad! Drink to the King’s health with us?” One holds out a cup; the other has a coin in his fingers.
- **Choices.** “I’ve a trade and a mother” (with `G.aura >= 20` they laugh and let you go; otherwise they press harder). “Take the cup”: they press the King’s coin into your hand, and the choice comes up: “Drop the coin!” or “Keep it.” Keeping it means you’ve enlisted, so they grab you: both become culprits, and Strike or a run gets you free. Walking away: they follow and one grabs your arm (a culprit).
- **Reward.** +2 Aura for getting away with your freedom, once a day.

#### 5 · The Watch and the *livret*

- **When.** 21:00–5:00, Friday to Sunday: two men of the Watch with a lantern (`mkSol('guet', …)` and a lantern light cone). From Monday the Watch is gone, and two militiamen with a pike ask instead: “Who goes there? Faubourg or stranger?”
- **Sneak.** The lantern’s cone is a normal vision cone. Keep out of it and they pass by.
- **Stopped.** “Your *livret*, journeyman.” Showing it costs 10 game minutes while they read it by the lantern. If the player has Heat: “Moreau… we’ve heard that name.” Then pay 2 sous (“for the lamp oil”) or run, which adds 1 Heat.
- **The militia version** asks one question and lets a Faubourg man through. It shows how the street changed hands in two days.

#### 6 · The drunk

- **When and where.** Saturday and Sunday evenings, and all day Monday (*Saint Lundi*, the Monday many artisans took off); near taverns, the quays and outside the walls.
- **The scene.** A journeyman blocks the way, swaying: “You! You looked at me.”
- **Talk.** With `G.aura >= 25` he decides he likes you and wanders off singing (+1 Aura).
- **Rally.** Bystanders pull him away (+2 Aura).
- **Strike.** Wait for him to swing first: then he’s a culprit and goes down at no cost (+3 Aura for a clean knock-down). Hit him first and it’s an ordinary `hitCivilian`, with its penalties. Either way he gets up and staggers off singing “Malbrough”.

#### 7 · Street dice

A straight game of chance. No cheating anywhere: no loaded dice, no sleight of hand, no skill timing, no NPC who cheats or gets caught cheating. Both sides play fair and the dice decide.

- **Where.** Three or four men crouched round a coat spread on the cobbles: on the quays, outside tavern doors, near the Gardes Françaises barracks and the Champ de Mars camp edge. Busy and quiet districts alike.
- **The scene.** “Passe-dix! Over ten wins. You in, joiner?”
- **The game: passe-dix.** The player bets 1 or 2 sous and throws three dice. A total over 10 (11–18) wins the stake back plus the same again; 10 or under loses the stake. With three fair dice that’s exactly even odds (108 of 216 throws win).
- **The throw.** Three dice tumble on the coat for about a second (a small physics-free spin and bounce is enough), then show their faces. The men react: a groan or a laugh. Use plain `Math.random()` for each die, 1–6, fresh every throw. No streak correction and no pity rule.
- **Limits** (shared with the guinguette through `G.gigs`): 3 throws a day in all, and once net winnings for the day reach 4 sous the men won’t play him again: “Enough! Go and spend it.” The player needs at least 2 sous to sit down. Losses are not capped beyond the 3 throws.
- **Walk away** any time with no penalty.
- Write it once as `passeDix(stake)` so the guinguette anchor can call the same function.

### Encounter history notes

The encounters teach through what happens, not text. Items marked *check* need a source before they appear as a stated fact.

| Encounter | The history |
| --- | --- |
| The stuck cart | Most Paris streets had one gutter down the middle, and the city’s mud was famous. Carts, porters and riders shared the same narrow streets. |
| Posters | Royal ordinances and police orders were pasted up by licensed bill-posters (*check*: their number and rules). In July 1789 crowds tore royal notices down. |
| The pickpocket | Crowds round criers, sellers and readers were where pickpockets worked. The Palais-Royal gardens were notorious for them. |
| The recruiters | Recruiters (*racoleurs*) worked the Quai de la Ferraille with drink, a drum and the King’s coin. A man who took the coin, drunk or sober, could be held to serve. The game’s sergeant already explains this. |
| The *livret* | Journeymen were required to carry a *livret*, a workbook their masters signed, so the police could check who they were and who they worked for (*check*: the 1781 date). |
| The militia | From 13 July the city’s new militia patrolled the streets in place of the Watch, and checked strangers at night. |
| The drunk | Wine was cheaper in the taverns just outside the toll wall, and many artisans took Monday off by custom, *Saint Lundi*. |
| Street dice | Dice games were played in taverns and on the street, though the police banned gambling in public (*check*: passe-dix rules and the bans). |

### Encounter build steps and tests

Build in four steps; stop after step 2 to report.

1. **The director:** `ENCOUNTERS`, `updEncounters`, pacing, quiet and busy districts, daily caps in `G.gigs`. Test it with a placeholder encounter that just says a line.
2. **The poster upgrade and the stuck cart.** These two are the “grass”: get their feel right first. **Checkpoint:** report how often encounters fire on a walk from the Faubourg to the Place Louis XV and back, and describe the poster tear.
3. **The pickpocket, the recruiters, the drunk and street dice.**
4. **The Watch and the *livret*,** with the militia version from Monday.

| Test | Expect |
| --- | --- |
| Walk from the Faubourg to the Place Louis XV at 10:00 | Encounters about every 30 seconds through the Marais and Saint-Honoré; fewer in the Faubourg and Les Halles. |
| Stand still for two minutes | Nothing fires. |
| Start a mission, a favour, a cast beat or an escort | No encounter starts until it ends. |
| Tear three posters on one street | Strips flutter down; a small cheer on the third. |
| A pickpocket with 1 sou in the purse | Never happens. |
| Catch the pickpocket | +1 sou over what you had. |
| Keep the recruiter’s coin | They grab you; Strike or run frees you. |
| Night on Friday, then on Monday | The Watch asks for the *livret*; on Monday, the militia asks “Faubourg or stranger?” |
| Hit the drunk before he swings | Ordinary `hitCivilian` penalties. After he swings: free. |
| Throw passe-dix 10,000 times in a debug loop | Close to 50% wins; no pattern across throws. |
| Throw dice 3 times on the street, then visit the guinguette | No more throws that day. |
| Win 4 sous at dice in one day | The men refuse further play that day. |
| A day’s caps | No kind past its cap; never the same kind twice in a row. |
| Low graphics | No more than 3 encounter NPCs. Frame rate unchanged. |
| An old save code | Loads; nothing new is saved. |

## District anchors

Four small places give the empty districts something to do. Each is short and pays about half of the lowest main job: read `PRESS_PAY` and `BARGE_PAY` and set each anchor’s pay below both. Each one closes on the day history closed it, and each sends the player back toward a main story.

| Anchor | District | Open | Activity | Leads back to | Closes |
| --- | --- | --- | --- | --- | --- |
| Gardes Françaises barracks | Faubourg Saint-Honoré (verify site) | Fri–Sat 17:00–21:00 | Carry bread and wine to the gate | Antoine; the Tuesday cannon | Sunday evening |
| Champ de Mars camp | Invalides / Champ de Mars | Fri–Mon 8:00–18:00 | Sell bread to sentries | Konrad; desertion rumours | Night of 14–15 July (verify) |
| Boulevard theatre | Boulevards (Boulevard du Temple) | Fri–Sat 15:00–20:00 | Scene-shifting and mending flats | The Sunday procession; the Tuileries charge | Sunday afternoon |
| Guinguette at La Courtille | Northern Faubourgs, outside the wall | Fri–Sat 18:00–23:00, Sun all day | Cheap wine, dice | La Fouine; the burning barrières | Monday (the barrière burns) |

Pin each anchor only while it is hiring, as with other jobs.

### Gardes Françaises barracks

The French Guards drank and talked with Parisians all that summer. The player carries a basket of bread and a jug to the barracks gate (a short `sack`-style favour) and lingers for one exchange.

- Soldier lines, one per visit: “They can order us to fire. They can’t make us aim.” / “Half my company’s from the Faubourg. What would I shoot, my cousin?”
- If batch one’s Antoine is met, he’s at the gate on the second visit and calls the player by name. `castRel('antoine', +1)` once.
- Sunday evening the barracks empties: the Guards have gone to fight the Royal-Allemand. A sentry: “Not tonight, friend.” The anchor closes and becomes a history card on the Tuesday cannon.

### Champ de Mars camp

Swiss regiments, dragoons and hussars are camped by the École Militaire. The player sells bread to sentries at the camp edge. `mkSol` sentries stand in a line; the player can’t go past them.

- Most sentries speak no French. One trades a coin for bread and says a single French word: “Merci.”
- With Konrad (if `G.cast.rel.konrad >= 1` and it’s after K1), he can translate on one visit: “He asks if Paris will fight. He says nobody here wants to.” This feeds a rumour in the camp’s district and the Faubourg: “The Swiss won’t march.”
- Monday: officers shout, the sentries look nervous, and fewer stand on the line. Show it with fewer sentries; don’t comment.
- The camp is empty on the morning after the Bastille falls. Leave the tents and drop the soldiers.

### Boulevard theatre

The boulevard theatres needed carpenters. This is the best-fitting job for a joiner. The player mends a flat or a trap door using the existing `timingGame` (planing rhythm), then watches 10 s of a show from the wings.

- Show stays light: a pantomime with a harlequin and a painted moon. No dialogue needed.
- **Sunday afternoon the crowd arrives.** If the player is here on Sunday between 14:00 and 17:00, a crowd pours down the boulevard carrying wax busts of Necker and the Duke of Orléans, shouting “Close the theatres! Paris is in mourning!” The manager drops the curtain.
- The player can join the procession. It walks west and ends in the existing Sunday Tuileries/Royal-Allemand event. That puts the player at the main event without a pin.
- The theatre stays closed for the rest of the game.

### Guinguette at La Courtille

Outside the toll wall, wine pays no city duty, so Parisians walk out to drink. A long table, a fiddler and noise.

- **Dice: passe-dix.** The same passeDix() game as the street-dice encounter, sharing its daily caps. Here it’s always available while the guinguette is open, so players who want dice know where to go.
- If batch one’s La Fouine is met, she’s at the end of the table: “Wine’s half the price out here. Funny how a wall does that.” She offers nothing new; this is a place to find her.
- Sunday night and Monday morning the crowd here walks to the nearest barrière and burns it. The player can join (Heat +1, Aura +1) or watch. After that the guinguette is open but quiet: wine now comes in untaxed, and the line on the barrières belongs in a history card.

**Optional, low priority.** A Loterie royale ticket seller under the Palais-Royal arcades: 1 sou per ticket, one draw on Tuesday morning, almost always a loss. One line from the seller: “The King’s lottery. Everybody wins, someday.”

## Debrief additions

Add one card per character the player met, plus one closing question. Each card states what happened next in two or three plain sentences. Don’t tell the player what to think.

**Lucien** (if L1 played):

- The Declaration of the Rights of Man was passed on 26 August 1789. Three days later, about thirty free people of colour met in a Paris lawyer’s office to ask whether it included them.
- That December they petitioned the National Assembly for the vote. One of them, Vincent Ogé, had joined the Paris militia. He went home to Saint-Domingue, took up arms for those rights, and was executed in 1791.
- The same year, enslaved people in the north of the island rose up. In 1804 Saint-Domingue became Haiti, the first nation founded by people who had freed themselves from slavery.
- If L2 succeeded, add: “Lucien walked home past the Watch with you. Whether the new France would count him was still undecided.”

**Konrad** (if K1 played):

- Half the King’s troops around Paris that July came from foreign regiments. After the Royal-Allemand charge, “German” became a word Parisians shouted at people.
- In 1791 the foreign regiments were folded into the ordinary French army. Soldiers were now meant to serve the nation, not a king.
- If K2 succeeded: “You walked Conrad home. In his own street he was a neighbour. A mile away he was a foreigner.”

**Closing question** (if either card shows): “That week Paris started calling itself the Nation. Who was in it, and who decided?”

## Build order and tests

Build the street encounters first, using the steps and checkpoint in their own section (skip any part already in the build). Then build in this order, and playtest after each step:

1. `ST_.escort` with a test follower on an empty street. Check the trail, the waiting, and follower detection.
2. Lucien: `CAST` entry, L1 at the café, L2 escort, then L3 and L4.
3. Konrad: K1 lines at the bench, K2 escort with `hunt` crowds and the Faubourg boundary, then K3 and K4.
4. The four anchors, one at a time, each with its closing day.
5. Debrief cards and the closing question.

Tests:

- [ ] A player who never meets Lucien or Konrad sees no change to batch-one or batch-two beats, rel values or rumours.
- [ ] Typing “Lucien”, “Sénac”, “Konrad” or “Conrad” to Vasseur gives the “Nobody pays me for him” line and is never locked as a target.
- [ ] In L2, letting Lucien into a lantern cone fails the beat with no Heat for the player.
- [ ] Friday’s L2 failure leaves Saturday’s L2 open.
- [ ] Lucien’s Saint-Honoré lodging doesn’t overlap the hurdy-gurdy boy.
- [ ] K2’s hook waits until batch two’s Sunday 19:00 Babet scene ends.
- [ ] In K2, a hunt crowd spotting Konrad triggers the speak-for-him stop, and Aura 3 passes it.
- [ ] Crossing into the Faubourg Saint-Antoine despawns following hunt crowds within 30 m.
- [ ] K4’s offstage line plays when the Bastille falls offstage.
- [ ] Each anchor stops hiring on its closing day, and its pin goes with it.
- [ ] Anchor pay stays below `PRESS_PAY` and `BARGE_PAY`.
- [ ] Passe-dix stops after 3 rounds a day, and net winnings never exceed 4 sous a day.
- [ ] Joining the Sunday theatre procession delivers the player to the Tuileries event in time.

## History notes and things to verify

The core facts below come from sources found while drafting. The items in the second list are from memory or are design choices; check them before they go into a history card.

**Sourced:**

- The 1777 Declaration for the police des Noirs barred people of colour from entering the kingdom ([paris.fr](https://www.paris.fr/pages/police-des-noirs-surveiller-enfermer-exclure-recherche-36656)). Paris held roughly 3,500–4,375 people of colour ([Erick Noël, Project Manifest](https://www.projectmanifest.eu/?p=11130)).
- About thirty free people of colour met at the lawyer Joly’s office on 29 August 1789 ([Parcours Révolution](https://parcoursrevolution.paris.fr/en/points-of-interest/52-free-people-of-color-speak-out)). Their December petition asked for representation ([Colony in Crisis](https://colonyincrisis.lib.umd.edu/1789/12/02/request-and-petition-from-the-citizens-of-color-of-the-french-isles-and-colonies-december-2-1789/)).
- Ogé had joined the Paris militia by October 1789 ([Vincent Ogé, Wikipedia](https://en.wikipedia.org/wiki/Vincent_Og%C3%A9)), worked with free artisans and servants in Paris, and was executed in 1791 ([BlackPast](https://new.blackpast.org/?p=36953)).
- Many Parisian ébénistes were foreign-born and worked in the Faubourg Saint-Antoine; guild dues were higher for outsiders ([The Met](https://www.metmuseum.org/essays/the-golden-age-of-french-furniture-in-the-eighteenth-century)).
- About half the 25,000 regular troops around Paris and Versailles came from foreign regiments; the Royal-Allemand clashed with the crowd between the Place Vendôme and the Tuileries ([Storming of the Bastille, Wikipedia](https://www.Wikipedia.org/wiki/Comte_de_Solages)). It was made up of German-speakers, French-born and immigrant ([Royal-Allemand, Wikipedia](https://en.wikipedia.org/wiki/Royal_German_Cavalry_Regiment)).
- The Champ de Mars camp held Swiss regiments plus dragoons and hussars at the École Militaire; toll gates were burned on the night of 12 July ([Révolutions de Paris, trans. Darrow](https://history.dartmouth.edu/sites/history.dartmouth.edu/files/rev1789english.pdf)).
- The Bastille garrison included 32 Swiss of the Salis-Samade regiment. Foreign regiments were merged into the line in 1791 ([foreign regiments, Wikiwand](https://www.wikiwand.com/en/List_of_Royal_French_foreign_regiments)).

**To verify:**

- [ ] Site of a Gardes Françaises barracks to use for the anchor.
- [ ] When the Champ de Mars camp withdrew (night of 14–15 July?).
- [ ] Busts of Necker and Orléans taken from Curtius’s waxworks on 12 July, and the theatres closed the same afternoon.
- [ ] La Courtille guinguettes outside the barrière de Belleville, and which barrière near it burned.
- [ ] Passe-dix rules in 18th-century taverns.
- [ ] Loterie royale details (founding year 1776, draw frequency).
- [ ] What paperwork a free man of colour in Paris actually carried after 1777, so Lucien’s “permit” line is accurate.
- [ ] Saint-Domingue uprising (August 1791) and Haitian independence (1 January 1804) wording for the debrief.

* Design choices, not history: Lucien, Konrad, Madeleine and the Swiss prisoner scene are invented.

## As built

The brief was built with these changes, agreed before work began.

- **Cut:** the Gardes Françaises barracks anchor and the Loterie royale.
- **The Champ de Mars camp** is a carrying job for a baker’s wife. The rolls are hers; Jean-Baptiste carries her basket down the line of Swiss sentries, so the job never gives bread. Friday to Monday, 8:00–18:00, 4 sous (3 on Monday, when the line is thinner). The last sentry asks something in German. If Konrad knows the player, he translates it once (“He asks if Paris will fight. He says nobody here wants to”), and it goes round as a rumour.
- **The guinguette** is À la Treille, outside the Barrière Saint-Martin, and isn’t named La Courtille. A cup of wine costs 1 sou and clears Heat like a tavern. Its game of passe-dix shares the street game’s daily limits. From Sunday, La Fouine drinks there, for players who know her. At 20:45 on Sunday the drinkers get up and go to burn the barrières: batch one’s burning, not a second one. On Monday the charred barrière stands outside.
- **The theatre** is the Ambigu-Comique, beside Curtius on the Boulevard du Temple. On Friday and Saturday, 15:00–20:00, it hires a joiner to plane a sticking trap door (5 sous), and a parade plays on a trestle stage outside. On Sunday afternoon, after the news, the procession with the busts shuts it (“Relâche!”). Walking with the busts hands the player into batch one’s Sunday march.
- **Lucien’s paper** is a *cartouche*. Vasseur has a line for each man and never takes either as a target.
- **L4** is Lafayette’s draft declaration of 11 July.
- **Konrad’s debrief entry** gives the Royal-Allemand’s German-speaking French subjects, and says the 1791 merger left out the Swiss, who were disbanded in August 1792. Sunday night’s hunt for “Germans” is the game’s own story. The debrief lists it among the inventions and keeps it out of “What was real”.
- **Encounters** fire about once every 45 seconds of walking, not every 30.

### The things to verify

- Barracks site: not needed, since the anchor was cut.
- Busts and theatres: confirmed. The crowd took the busts of Necker and Orléans from Curtius’s and made the theatres close that afternoon ([Slate](https://www.slate.fr/story/258312/madame-tussaud-element-declencheur-involontaire-revolution-francaise-1789)).
- Lucien’s paperwork: a *cartouche*. A 1783 order renewed the cards that Black people and people of colour in Paris had to carry ([arrêt of 1783, University of Delaware](https://digitalcollections.udel.edu/Documents/Detail/arret-du-conseil-detat-du-roi-pour-le-renouvellement-des-cortouches-des-noirs-autres-gens-de-couleur-qui-sont-a-paris.-paris-imprimerie-royale-1783./367146)).
- Debrief wording for Saint-Domingue and Haiti: the 29 August meeting, the December petition (worded as “equal rights”, which is closer to the petition than “the vote”), Ogé, August 1791 and 1804, as sourced above.
- Lafayette’s draft: read to the Assembly on 11 July ([Encyclopedia Virginia](https://encyclopediavirginia.org/primary-documents/lafayettes-draft-of-the-declaration-of-the-rights-of-man-and-of-the-citizen-july-11-1789/)).
- Konrad’s epilogue: the guilds were abolished in 1791, after which a licence (the *patente*) was enough to set up for yourself.
- Still open: when the Champ de Mars camp withdrew. The game closes the job on Tuesday. Passe-dix follows the usual description (three dice, over ten wins), not a period source. La Courtille is not used.
