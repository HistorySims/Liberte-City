# Liberté City: the informer and the debtor's son (Claude Code prompt, batch 2)

Dec 13, 2026 · @Tim

## Your task and design rules

Add five more lives to Liberté City on top of the batch-one cast system: **Inspector Vasseur** of the Saint-Antoine police quarter, **Babet Garnier**, a milliner's girl who informs for him, and the **Roussel** family: **Colas** (16), his father **Denis** in debtors' prison, and his mother **Marie-Jeanne**. Do not start until batch one is merged and has passed its playtest table. Batch two reuses `G.cast`, `CAST_BEATS`, `castTick`, the rumor graph and the `ST_.sneak/chase/hold` steps, and adds no parallel system.

Batch two adds four things batch one did not have:

1. **The informer thread.** The player is recruited, gets leads, and **types a name** into the inspector's notebook. Typing is a moral act, not a menu pick.
2. **One target that depends on the player.** The inspector's big lead points at the cast member the player is closest to. Different players betray different people.
3. **Monday's fork.** The breaking-open of La Force (where Denis is held) and the raid on the Garde-Meuble happen the same day. Colas does whichever one the player skips, alone.
4. **The first side-story interior:** the Garde-Meuble, with carryable loot.

The design rules from batch one still hold:

- **Show, don't tell.** No new bars, meters, relationship screens or quest arrows. State lives in hidden values and comes out in what people say, where they stand and who turns up.
- **Not a soap opera.** No secret children, love triangles or deathbed reveals. People want bread, work, safety and their family out of prison. The drama comes from those wants colliding.
- **Sourced or flagged.** Every claim on a history card is sourced in the Sources section or marked as invented in the debrief.
- **The week goes on without you.** Every beat has an offstage outcome. A player who meets these people only on Friday and Tuesday still finds a coherent story.

Four rules specific to these characters:

- **The inspector is not a villain.** He believes informers prevent volleys. He is partly right, and that makes him dangerous.
- **Babet is never proved right or wrong.** She is frightened, not stupid. A player who leaves thinking she had a point is a success.
- **Colas leads where Toinot follows.** He takes risks for glory as well as for his father, and the game lets both be true.
- **The world answers, the game never judges.** No text tells the player that informing was wrong. People find out, or they don't.

## Hard constraints

A player who ignores these five must get exactly the game as it stands after batch one: the same bread loop, the same story and the same frame rate.

**Do not change**

- Story missions, their order, timing or outcomes. Batch two adds no step inside a story mission.
- Batch-one characters' code. Batch two touches them only through `castRel`, `castRumor`, new keys in their `st` (deep-filled by `castInit`) and the target lock. A player who never speaks to the five must finish the week with batch one's state and outcomes exactly as batch one alone would leave them, so every batch-two effect on a batch-one character needs the player's own part in it.
- Story flags. The only exception: the Garde-Meuble may set `G.weapon`, the way `pikes` already does.

**Bread and money**

- No cast beat gives loaves or flour (the batch-one rule).
- No beat pays more than 6 sous.
- The crate job is a day's wage, not a beat. Pay it through `gigDone` with `CRATE_PAY = [13, 13, 0, 0, 0]`: the best wage of the week, on Friday and Saturday only. List it with the other day jobs, the way `press` is listed.
- The inspector pays at most 6 sous a name and at most 15 sous across the week.
- Garde-Meuble loot sells for at most 6 sous an item, with 2 sales a week at most, at the old-clothes stalls by the Pilori des Halles. Arms never sell.

**The name field: the only new piece of UI**

- One single-line text input, shown inside the existing `talk()` panel, and only when the inspector or the militia asks for a name. No bars, meters or quest arrows. Map pins only for day jobs and historical events (see "Drawing the player in"), never for a character's own beats.
- While the field has focus, game keys are off. Enter submits. Escape or an empty submit means "say nothing".
- **Never store, echo, display, log or send the typed text.** Keep only the result of matching: a cast id, `'unknown'` or `'none'`. No line in the game ever repeats what the player typed. Students will type classmates' names and worse, and the game must never show them back.
- On touch screens, scroll the panel so the field sits above the on-screen keyboard. Test on a phone.

**The story comes first**

- The batch-one priority rules hold. Cast prompts hide during story missions, cast beats never start while any mission runs, and invitations, the Necker news and the forced march keep priority.
- La Force and the Garde-Meuble are cast missions, not story missions. Starting either one closes the other offstage.
- The Garde-Meuble interior cannot be entered while a story mission runs. If a story beat comes due inside, fade the player out to the door first.

**Saves and time**

- All new state lives in `G.cast`, deep-filled by `castInit`. Old save codes, including batch-one codes, must load.
- The code must work with both clock models (the batch-one rule). Every timed decision goes through `castTick`.
- Saving inside the Garde-Meuble stores the position outside its door, as saving in the nave does.

**Performance**

- The batch-one caps hold: fixtures exist only near the player, at most 4 bystanders per cast NPC (2 on low graphics), and cast work is throttled to 3 to 4 times a second.
- Build the Garde-Meuble set on first entry, not at load, and hide it on exit.
- At most 12 loose props inside the set and 3 outside it (in hands or dropped in the street). Remove dropped props outside once the player is 60 m away.

**Two fixes before starting**

- Replace the seven `RT.attic || RT.nave` checks with one `indoors()` helper that also covers the Garde-Meuble.
- Keep names apart. No new first name or surname may sit within one edit of an existing one, or the name matcher will confuse them. The names in this brief are checked against batch one in "The informer system".

## Read these first

Read the batch-one brief (`docs/cast-batch-1.md`) and everything below before writing code. Line numbers refer to the file before batch one and will have moved; search by name.

| What | Where | Batch two uses it to |
| --- | --- | --- |
| Batch-one cast system: `CAST`, `CAST_BEATS`, `castNew`, `castInit`, `castRand`, `castTick`, `castDayEnd`, `castRel`, `castRumor`, `CAST_TEXT`, `CAST_RUMORS`, presence and `gravity` | wherever batch one put them | add five entries and their beats; build no parallel system |
| `ST_.sneak`, `ST_.chase`, `ST_.hold` and the culprit rule | batch one | action beats B1, B2 and B6 |
| `LOC` | \~3921 | add `ruin`, `laForce`, `milliner`, `rousselShop`, `gmDoor`, `fripier`, `comtesse` |
| `districtAt()`, `DISTRICT_SUB` | \~3649 | La Force is in The Marais, the milliner in Saint-Honoré, the comtesse's hôtel in the Faubourg Saint-Germain |
| `bld`, `RESV`, `NOGO`, `streetSign`, `SIGNS.add`, `doorAt` | \~1468–1701 | place the Réveillon ruin, the La Force gate and two shop signs |
| The Garde-Meuble façade and sign ("GARDE-MEUBLE DU ROI") | \~1618 | its door, about (−282, −10.5) facing the square, leads into the new interior |
| The nave set: `NV`, `buildNave`, `enterNave`, `leaveNave`, `exitNave`, `naveBounds`, `naveCamera`, `NAVE_OK` | \~6573–6880 | template for the Garde-Meuble set |
| `save()`, `makeCode()`, `placeAt()` | \~3622, \~6067, \~4115 | treat the new interior the way they treat the nave |
| The seven `RT.attic \|\| RT.nave` checks | search | replace with `indoors()` |
| `talk()`, `showLine`, `chooseLine`, `endTalk` and the click handler on `#dlg` | \~3803–3814 | host the name field. A click anywhere on `#dlg` calls `nextLine()`, so the field must stop its own clicks |
| `isTyping(e)` in the keydown handler, and the save-code box `codeIn` | \~627, \~6115 | keys are already ignored while a field has focus; copy the box's Enter handling |
| `ST_.carry`, `P.carry`, `P.carrySpd` | \~7116 | add weight and a team carry |
| `addBreakable({ kind: 'door', crowd: true })`, `crowdSmash` | \~3465, \~7123 | the La Force gate, built like the Abbaye door |
| `gigGardes`, the Abbaye break | \~7285–7294 | model for B4 and its "What really happened" card |
| Maître Brune's police spies, `mkSol('guet', …)` | \~7260–7280 | the Watch in B6; the inspector knows Brune's spies |
| The `pikes` mission and Gérard's prompt | \~7298–7306, \~7615 | Colas is Gérard's apprentice |
| `PRESS_PAY`, `BARGE_PAY`, `gigDone` | \~7130 | add `CRATE_PAY` |
| `GOSSIP` (the Réveillon line), `HEARD`, `updGossip`, `BARKS`, `MEMORIES` | \~5465–5510 | rumors about the ruin, La Force and the Garde-Meuble |
| `hitCivilian`, `hitSoldier`, `playerStrike`, `playerRally`, `RT.rallyHook` | \~3466–3504 | action beats |
| `crime()`, `addHeat`, `heatStars` | \~3697–3703 | the "Thief!" when loot is sold; the ambush at the ruin |
| `G.weapon`, `weaponReach`, `PROP` | \~3452, \~3554 | an antique sword from the Garde-Meuble |
| `LOC.canL`, `LOC.canR`, `bastilleMission`, `forcedBastille` | \~3925, \~7440 | the Siamese cannon on Tuesday; Colas and Denis at the Place |
| `G.kid`, `LOC.mother`, `LOC.sister` | state, \~3921 | Jean-Baptiste's family, whom the inspector never targets |
| `deed()`, `G.st.acts` | \~3695 | each name given and each rescue becomes a deed |
| `endDay`, `jumpDay`, `showDebrief` | \~4137, \~6085, \~7906 | the target lock, skipped days and the debrief |

## Architecture

Batch two is five more `CAST` entries, their `CAST_BEATS`, and four small systems on top of batch one: a names table, leads, the target lock and one interior. Everything else reuses batch-one code.

### Five more cast entries

Same shape as batch one, with one addition: `lead`, the text the inspector uses if this person becomes the target (see "The informer system").

```js
CAST.inspector = { name: 'Inspector Vasseur', net: 'police', allies: [],
  init: () => ({ meet: 0, lead: null, paid: 0, lies: 0, dropped: false, forges: null, fate: null }), /* slots, gravity: 0 */ };
CAST.babet = { name: 'Babet Garnier', net: 'ruin', allies: ['mj'],
  init: () => ({ hinted: false, ribbon: 'on', dilemma: null, exposed: null, job: 'kept', pay: null }) };
CAST.colas = { name: 'Colas Roussel', net: 'forge', allies: ['mj', 'denis'],
  init: () => ({ patience: 3, guilt: 2, glory: 1, monday: null, armour: false, sword: false, apprentice: 'kept', tue: null }) };
CAST.denis = { name: 'Denis Roussel', net: 'forge', allies: ['mj', 'colas'],
  init: () => ({ free: false, freedBy: null, fed: [], carriage: null, home: null }) };
CAST.mj = { name: 'Marie-Jeanne Roussel', net: 'forge', allies: ['denis', 'colas', 'babet'],
  init: () => ({ stock: 3, creditor: null, atForce: false }) };
```

New keys on `G.cast`, deep-filled by `castInit`:

- `learned[id]`: the day the player first heard this person's name spoken. Only learned names can be given.
- `named`: a list of `[day, by, to, who, kind]`. `by` is `'jb'` or `'babet'`; `to` is `'inspector'` or `'militia'`; `who` is a cast id, `'stranger'` or `'unknown'`; `kind` is `'true'`, `'wrong'`, `'lie'` or `'none'`. Ids only, never typed text.
- `target`: the cast id the inspector's big lead points at, locked on Saturday night.
- `leads`: ids of leads given. Each also goes into `G.cast.promises`, so the ledger lists it in words.

### What standing warm shows

Only three of the five have a perk. No toast ever names a relationship.

| Character | When warm, the player sees |
| --- | --- |
| The inspector | He tells you what the troops have been ordered to do on Monday, and which streets to keep off on Tuesday. He never greets you in the street; warm, he nods once. |
| Babet | She tells you which hôtels are packing, and one rumor a day comes from her: carriages, crates, who has left. |
| Colas | When you Rally, Colas comes first and counts beyond `crowdCap()`. He shouts "With Moreau!" |

### The names table

`NAMES` covers everyone the player can name: the five, batch one, Gérard, Maître Brune, Jean-Baptiste's family, himself, and the stranger of the first lead. Matching rules are in "The informer system".

```js
const NAMES = {
  colas:     { first: ['colas', 'nicolas'], last: ['roussel'] },
  denis:     { first: ['denis'], last: ['roussel'] },
  mj:        { first: ['mariejeanne'], last: ['roussel'] },   // a compound first name is one token, typed with a hyphen or a space
  babet:     { first: ['babet', 'elisabeth'], last: ['garnier'] },
  inspector: { first: ['etienne'], last: ['vasseur'] },
  stranger:  { first: ['barnabe'], last: ['lagrange'] },
  catherine: { first: ['catherine'], last: ['bourdon'] },
  angel:     { first: ['angelique'], last: ['ravet'] },
  jeanne:    { first: ['jeanne'], last: [] },
  antoine:   { first: ['antoine'], last: ['ferrand'] },
  abbe:      { first: ['abbe'], last: ['vallee'] },
  gerard:    { first: ['gerard'], last: [] },
  brune:     { first: [], last: ['brune'] },
  lucie:     { first: ['lucie'], last: ['moreau'], family: true },
  toinot:    { first: ['toinot'], last: ['moreau'], family: true },
  mother:    { first: [], last: ['moreau'], family: true },
  jb:        { first: ['jeanbaptiste'], last: ['moreau'], self: true }
};
```

Call `learnName(id)` wherever a line speaks the name aloud: introductions, gossip, the inspector's slips. A name the player has not learned counts as unknown, even if it is spelled right. Batch-one characters count as learned once met\[id\] is set, so their dialogue needs no edits. Gérard, Brune and the family count as learned from the start.

### Leads

`LEADS[id] = { who, at, day, from, to, text }`. `text` is a `CAST_TEXT` key that gives a place, an hour and a description, never a name. A lead never puts a marker on the map. The player goes to the place at the hour and sees who is there.

### The target lock

`castLockTarget()` runs once, at the moment the inspector hands over the target lead, so only a player who is in the thread can turn it toward a batch-one friend. If the player has not had the target lead by Sunday 10:30, `castTick` locks the target to Colas and relationships play no part. Babet then protects him by default, and nothing reaches batch one.

The pool is every cast member with a `lead`, minus the family, Babet, the inspector, Denis (in prison) and anyone already named. A lock on Monday morning, for a player who missed Sunday's meeting, also leaves out Jeanne and Antoine, whose sighting has passed. Score each by `rel[id]` first, then the number of days met, then `castRand('target-' + id)`. If nobody scores above 0, the target is Colas. Store the id in `G.cast.target`; it never changes.

### Hooks added to batch one's five

- **Time:** `castTick` fires the new timed decisions: the target lock's default at Sunday 10:30, Babet's Monday choice, the Watch's visit and the inspector's last night.
- **Night:** `castDayEnd(3)` settles Monday's fork. The target lock is not a night hook (see above).
- **Presence:** the inspector has no warm wave and no bystander cluster (`gravity: 0`). He only appears at the ruin, in the Faubourg street on Friday evening, in the Palais-Royal garden on Sunday, and outside the Châtelet on Monday evening.
- **Rumors:** new entries in `CAST_RUMORS`, using batch one's district reach.

## The informer system

The player is recruited, gets two leads, and types names into the inspector's notebook. The first lead is a stranger, as practice. The second points at whoever the player has grown closest to. By the time the player can name that person, on Monday night, the police have nobody left to send. The name goes into a book instead, and books get read.

### Two ways in

- **Babet's hint** at the end of a crate day (Friday or Saturday), if the player worked well and stayed out of trouble. See her character section.
- **The rubble job** at the Réveillon ruin, Saturday or Sunday morning (6 sous, 2 hours, `gigDone`). The inspector is watching who works there. "You clear rubble for Réveillon. He'll be grateful. So would I."

A player who takes neither never meets him, and never learns there was a door.

### The meetings

| When | Where | What happens |
| --- | --- | --- |
| Sat 12:00–13:30 or Sun 9:00–10:30, whichever comes first | The ruin | First meeting. The musket-ball marks, the speech, the first lead (Barnabé Lagrange). If this is Sunday, the target lead follows at once. The Saturday crate shift ends at 13:00 across Paris, so a player who works it meets him on Sunday instead. |
| Sun 9:00–10:30 | The ruin | If the first meeting was Saturday: he takes the first name, gives the target lead, and tells you Necker has been dismissed, hours before Paris knows. "I want to get ahead of this." |
| Sun 15:00–19:00 | Palais-Royal garden, near Brune's shop | He stands in the crowd while Desmoulins speaks. If you approach, he looks through you. No talk prompt. |
| Mon 9:00–10:30 | The ruin | If your first name led to an arrest, he is not there: B3, the ambush. Otherwise he comes for one minute: "Not here. Tonight, at the Châtelet, after seven." If the player missed Sunday's meeting, this minute is the target lead. |
| Mon 19:00–21:00 | Outside the Grand Châtelet (`LOC.chatelet`) | Last meeting. He takes the target's name if you give it, shows you the forge order, and pays for the last time. |
| Tue 20:00–22:00 | The ruin | He is burning his notebook. See "The notebook" below. |

### Typing a name

The inspector asks: "The name." The name field opens with two buttons: **Give the name** and **Say nothing**. The field closes and is emptied the moment it is submitted.

**Matching.** Normalize the input: strip accents, lower-case, keep letters, spaces and hyphens, and join hyphenated words into one token. Then join any two adjacent words that together make a compound first name in `NAMES`, so "marie jeanne" and "jean baptiste" match exactly like their hyphenated forms. Drop titles (*monsieur*, *madame*, *mère*, *maître*, *citoyen*). Compare each token with the aliases in `NAMES`, allowing one edit for aliases of up to 6 letters and two for longer ones. A compound first name also matches on its last part, so "Jeanne" alone hits both Jeanne and Marie-Jeanne. A surname hit scores 2, a first-name hit 1. Only learned names count.

**Ambiguity.** If the best score is shared by two or more learned people (a shared first name, or a shared surname such as Roussel or Moreau), the answer is ambiguous unless another token separates them. If everyone it could mean is family or Jean-Baptiste himself, use the family line instead.

| The player gives | The inspector says (never repeating the typed words) | Effect |
| --- | --- | --- |
| Nothing | First time: "Then come back when you have one." Second: "Then why are you here?" | Third refusal ends the thread: `dropped`. No pay. |
| The person the lead describes | "Good." He writes it down and counts out the coins. | 5 sous for the first lead, 6 for the target. A deed. |
| A real, learned name, but not the lead's person | "That one was nowhere near where I sent you. I'll keep the name anyway." | 3 sous. That person is `suspected`: questioned by the Watch offstage, and a rumor follows. An innocent pays. |
| A name that matches nobody learned | "There's no such man in this quarter. I'll look." Next meeting: "I looked." | 3 sous, `lies + 1`. At 2 lies he drops you. |
| An ambiguous name (see Ambiguity above) | "Which one? I know more than one." The field opens once more. | A second ambiguous answer counts as nobody. |
| Lucie, Toinot or the mother | "Your own family? Go home, Moreau." | Nothing. `rel` −1. |
| Vasseur | "I know where I live." | Nothing. |
| Babet | "I know her better than you do." | He tells her. Babet `rel` −2. |
| Jean-Baptiste | "Very good. Next." | Nothing. |
| Gérard | "Forges. Yes. I have a list." | Gérard goes on the forge list he crosses out on Monday. |

Pay never goes above 6 sous a name or 15 sous a week.

### The first lead: a stranger

"A man from Lyon buys wine for the porters at the Port Saint-Nicolas, below the Louvre, and talks about the Bastille's powder. Saturday evening, from five. Find out his name." (Sunday evening if the first meeting was Sunday.)

Barnabé Lagrange is a journeyman from Lyon, out of work since the winter, who walked to Paris for wages and found none. He talks big and means little. He tells you his name if you share a drink or ask straight. If you name him on Sunday morning, he is taken to the Châtelet that night, and on Monday morning his two comrades are waiting at the ruin (B3). Rumor: "They took the Lyonnais from the Port Saint-Nicolas." / "Who told?" Epilogue: he walks out on the 15th, when nobody can say what he was charged with. Named only on Monday night, he is never taken: nobody is left to send.

This is the practice round. It gives the player the inspector's own story to test: strangers stir up trouble. Barnabé is mostly hungry and loud, and the player finds that out by talking to him.

### The target lead

The lead is written for the locked target. The inspector also shows what he knows about the player, with a line chosen by target. The player sees the target at the named place and hour, then has until Monday night to decide.

| Target | The lead (no name, ever) | Where the player sees them | He shows he has been watching |
| --- | --- | --- | --- |
| Colas | "A boy of sixteen, burnt sleeves, a smith's apron. Tomorrow at noon he'll be wherever the crowd breaks something." | La Force or the Garde-Meuble, Mon 11:00–15:00 | "You've been at Gérard's forge three days running." |
| Marie-Jeanne | "A woman in a trimmer's apron has been asking the turnkeys at La Force how many men hold the gate." | La Force gate, Mon 11:00–15:00 | "You're in and out of the Roussel shop." |
| Angélique | "The fish-wife who set the price of the bakers' bread at Les Halles." | Her stall, Mon 15:00–18:00 (batch one's A3) | "You buy your fish from her and she lends you money." |
| Jeanne | "A laundress on a boat below the Left Bank quay is hiding a soldier." | The laundry boat, Sun 11:00 (batch one's A2) | "You cross the river more than a joiner needs to." |
| Antoine | "A deserter of the Gardes Françaises, a Picard, sleeps on a laundry boat." | The laundry boat, Sun 11:00 | Same line as Jeanne |
| The Abbé | "A chaplain from Notre-Dame carries the curés' letter round the parishes." | Notre-Dame or Saint-Lazare, Sun–Mon | "You light candles for a man who doesn't pray." |

### What naming the target does

The player can only name the target on Monday night. By then the Watch is falling apart and the police have nobody left to send. "There's no one to send. But I'll write it down. Someone always reads these books." The name goes into the notebook, a deed is recorded, and it matters on Tuesday night and in the epilogue.

Babet's choice on Monday morning is what can bite inside the week. If she gives the target's name at 11:00, the Watch comes for them (B6):

| Target | The Watch comes | If nobody stops it |
| --- | --- | --- |
| Colas | Mon 17:00–19:00, Gérard's forge | The street turns the Watch away. Gérard hears the boy was named: patience −1. |
| Marie-Jeanne | Mon 17:00–19:00, the Roussel shop | The street turns them away. She stays home on Tuesday. |
| Angélique | Tue 8:00–10:00, her stall | The market women turn them away. Her standing rises; she trusts the player less if she learns why. |
| Jeanne | Mon 16:00–18:00, the laundry boat | She is questioned on the quay. If Antoine is still `hidden`, he is found: batch one's `barracks`. |
| Antoine | No visit | The loyal sergeant in A5 has his name: A5's offstage result becomes `barracks`. |
| The Abbé | No visit | A summons from the Archbishop's office in August, in the epilogue. |

### The notebook

On Tuesday from 20:00 the inspector is burning papers in the ruin. If the player comes:

- **Let him burn it.** "Go home, Moreau. You were never here." Every name in it is gone, the player's included. `fate = 'burned'`.
- **Take it.** He hands it over without a fight: "Take it, then. Read your own name." The player now holds every name given this week, Babet's and his own among them. Burn it, keep it, or hand it in at the militia post. Handing it in exposes Babet and puts the player's own name in front of the militia: in the epilogue he is held overnight and let go at dawn. Keeping it: "You kept it, and never opened it again."
- **Call the militia.** He does not run. `fate = 'taken'`.

If the player does not come, he burns it (`burned`), unless someone named him at the militia post first.

### The other side of the keyboard

On Tuesday evening, after the Bastille (or from 20:00 if the player missed it), a corporal of the new district militia at the Faubourg's post asks: "Do you know any of the Lieutenant's spies in this quarter?" The same name field opens, with the same matching rules.

- **Vasseur:** he is taken, unless he has already burned his book and gone.
- **Babet:** she is taken in for questioning and her house is searched. `exposed = 'militia'`.
- **Anyone else:** an innocent is questioned. `wrong`, and a rumor.
- **Nothing:** "Keep your eyes open, citizen."

The player who informed on Saturday can inform on the informers on Tuesday. The game never comments on it.

## Character 1: Inspector Vasseur

A police inspector who believes informers prevent volleys. His story asks what order costs, and who pays for it.

**Who he is.** Étienne Vasseur, about fifty, inspector of police for the Saint-Antoine quarter for fourteen years. He knows the Faubourg street by street. He stood behind the troops at Réveillon's in April and worked the inquiry afterwards. He knows who threw the roof tiles, and he saw what happened to the men who were caught. Since then he has been afraid of the soldiers, not the people. If he knows the names before the crowd forms, the problem stays with the police and the army never comes.

**How he shows it.** He gives his name at the first meeting, as an officer would: "Vasseur. Inspector of this quarter." He never hands money to an informer: he sets the coins on a stone and steps back. He never sits down with you. He meets you in the burnt works and makes you look at the musket-ball marks in the plaster. "Twenty-five of your neighbours died here, over a rumour. If I'd known on the 26th who was carrying it, they'd be alive." He quotes the lowest count. "Men like you are why I can sleep. I don't have to like you."

**His bread.** He bought his office, like every inspector since 1708, and means to retire on it. By Wednesday it is worth nothing.

**Grounding.** The Lieutenance générale de police, founded in 1667, ran Paris through commissaires, inspectors and a web of paid informers the city called *mouches*, flies. The Lieutenant General resigned within days of 14 July 1789, and the city took over policing. Police registers were kept at the Bastille. In the early 1790s Pierre Manuel printed names from the police archives in *La Police de Paris dévoilée*, though he had once informed for the police himself. Maître Brune's spies in the Palais-Royal are already in the game; they are Vasseur's colleagues' men.

### His state and decisions

- `meet` (0–3), `lead`, `paid` (sous, at most 15), `lies` (0–2), `dropped`, `forges` (`listed`, `crossed`), `fate` (`burned`, `taken`, `fled`).
- **His small refusal, Monday night.** The Lieutenant has ordered a list of every Faubourg forge making pikes. He shows it to the player, Gérard's name on it if the player gave it, and then crosses it out. "A list like this ends with soldiers in the Faubourg. I was at Réveillon's." He does this whatever the player did. If Babet's name sent the Watch out that afternoon and they were turned away (B6), he says so first: "The last two men I had went to the Faubourg this afternoon. They came back without their hats." `forges = 'crossed'`.
- **He drops you** after three refusals or two lies. He says nothing about it; he simply isn't there at the next meeting.

### His week

| Day | Where | What he does | If the player is absent |
| --- | --- | --- | --- |
| Fri | The Faubourg street, 18:00–19:00 | A grey man walking slowly, looking at doors. No prompt. | Nothing. |
| Sat | The ruin, 12:00–13:30 | First meeting, if the player was recruited on Friday. | Waits half an hour, then leaves. |
| Sun | The ruin, 9:00–10:30; Palais-Royal garden, 15:00–19:00 | Takes the first name, gives the target lead, tells you about Necker. Watches Desmoulins. | Babet gets the target lead at 19:00 either way: the player's target if he took the lead, Colas if not. |
| Mon | The ruin, 9:00–10:30; the Grand Châtelet, 19:00–21:00 | The ambush happens without him, or he moves the meeting. The forge order and the last payment. | He crosses out the forge list anyway. |
| Tue | The ruin, 20:00–22:00 | Burns his notebook. | `burned`, unless named at the militia post first. |

### The moral tests

- **The stranger.** Barnabé is the inspector's theory in human form. Talk to him first and the theory falls apart.
- **The target.** Somebody the player likes, described without a name. The player has a day and a half to decide.
- **The notebook.** Burn the names, his and the player's together, or take them.
- **The militia.** The same keyboard, pointing the other way.

### Rumors

- "Somebody's been meeting the police at Réveillon's." / "In a burnt house? Who'd go there?"
- "They took the Lyonnais from the Port Saint-Nicolas." / "Who told?" (only if Barnabé was named)
- Tue: "The police are burning their papers." / "Let them. Saves us the trouble."

### Cold-entry lines

- Sat, the ruin: "You came for the rubble. Stay for the work."
- Mon, the Châtelet: "You're Moreau. Walk with me. Not too close."
- Tue, the ruin: "Come to warm your hands?"

### Outcomes (`out.inspector`)

`burned`, `taken` or `fled`, plus `forges`. The epilogue's first sentence follows the fate:

- `burned`: "In 1790 he found a clerk's post at the Hôtel de Ville. Nobody asked what he had done before."
- `taken`: "He was held for three weeks and released for want of evidence. His book was never found."
- `fled`: "He left Paris on the 16th and came back in the spring, under the same name."

The second sentence is the same in all three, and marked invented in the debrief: "On 17 July 1791 his battalion of the National Guard fired on the crowd at the Champ de Mars. He lowered his musket."

## Character 2: Babet Garnier

A milliner's girl who wants Monday to be an ordinary Monday. She is Lucie's mirror: the same age, the same trade crisis, the opposite answer. Hers is the view most Parisians held that week and players rarely meet: frightened, unpolitical, and against whatever costs her family wages.

**Who she is.** Élisabeth "Babet" Garnier, seventeen, trims bonnets in a milliner's workshop off the rue Saint-Honoré and walks across Paris every morning to get there. Her father printed wallpaper at Réveillon's and has had no work since the April riot, so she is the family's wage. They live by the ruin, on the rue de Montreuil. The shop's customers are the people about to leave Paris, and her job goes with them.

**How she shows it.** On Friday morning she is scrubbing "À bas Réveillon !" off the wall by her door. She carries a round bandbox at her hip. Her striped cotton jacket is better than her wages, because the shop wants its girls to look the part. On her cap she wears one green silk ribbon, a shop offcut and the only luxury she owns.

**Her bread.** A few sous a day and her dinner at the shop. Her father, a younger brother and a sister eat from it.

**Why she informs.** The inspector pays a small finder's fee for every man she sends him, and he told her the April riot was the work of paid strangers. Many Parisians believed that. So she names strangers: men she doesn't know, talking big in the wine shops. Her line is that she names nobody from her own street. She will put a Faubourg boy in the inspector's way for money, but she won't name one, and she thinks that is different.

**Grounding.** Paris's *marchandes de modes* had their own guild from 1776 to 1791 and made the trimmings, bonnets and finishings that went on court dress. Rose Bertin, the Queen's milliner, opened her shop on the rue Saint-Honoré. On Sunday 12 July Camille Desmoulins called for green cockades at the Palais-Royal. Green was dropped within a day because it was also the livery colour of the Comte d'Artois, the King's brother.

### Her state and decisions

- `hinted`, `ribbon` (`on`, `off`, `sold`), `dilemma` (`protected`, `named`, `asked`), `exposed` (`militia` or null), `job` (`lost` on Tuesday, when her mistress leaves Paris; only B8 saves her three days' pay). Her rel rises by 1 for each crate shift worked to the end, for catching the bandbox thief and for standing by her on Monday. It falls for leaving a shift early, losing the bandbox, or naming her.
- **The hint, Friday or Saturday at 13:00.** If the player finished the crate shift, has no Heat and no fights that day, and `G.aura < 40`: "I had you for trouble. Like the other Faubourg boys." / "...Maybe you're not." / "If you want work that pays better than crates, go to where Réveillon's used to be. Tomorrow, after the noon bell. Someone will find you." / "You didn't hear it from me." On Saturday the hour is "tomorrow, before Mass", to match the Sunday meeting. If `G.aura >= 40`, or she saw the player rally a crowd: "Go back to your speeches." If he left the shift early: nothing.
- **The finder's fee.** Never told to the player by her. At the second meeting the inspector says "She has a good eye, the Garnier girl", which is how the player learns her surname and her part.
- **Monday, 8:00–11:00: her dilemma.** The inspector sends her the same lead at 19:00 on Sunday, or at the moment of a Monday lock. At 11:00, or three hours after a Monday lock, she decides:
  - Target from the Faubourg (Colas, Marie-Jeanne): she gives a stranger's name and loses the inspector's money (`protected`). Exception: if `rel <= -2` and the player has informed, she names the target to cover herself: "He'd have it from you anyway."
  - Target from outside the Faubourg (Angélique, Jeanne, Antoine, the Abbé): she names them (`named`). "She's not from our street."
  - If the player finds her that morning, three choices: "Don't give the name" (`protected` if `rel >= 1`), "Give it. It's only \[first name\]" (`named`, and the player was part of it), or "Leave it to me" (`asked`: the name is the player's to give or keep, Monday night).
- **The green ribbon.** On Sunday afternoon people take her for a patriot, and she hates it. On Monday green is Artois's colour, and a woman in the street tells her to take it off. If the player tells her to, she does (`off`). If Lucie's cockade trade is running and the player has met Babet, Babet sells her the shop's ribbon offcuts on Sunday: she profits from the thing she hates (`sold`).

### Her week

| Day | Morning | Afternoon and evening |
| --- | --- | --- |
| Fri | 6:30 scrubbing the wall; 9:00–13:00 at the shop (the crate job) | The hint at 13:00. Home by 15:00. |
| Sat | 9:00–13:00 at the shop; three orders cancelled | B1, the bandbox, 14:00–16:00. The hint, if not given Friday. |
| Sun | 9:00 leaving the ruin as the player arrives. Neither says anything. | Sells ribbon to Lucie. Taken for a patriot. Word comes that the shop is shut until further notice: three days' pay lost. |
| Mon | 8:00–11:00 at home: the dilemma | Green is now Artois's colour. She stays in. |
| Tue | 8:00–10:00 B8: across a city in arms to get her pay before her mistress leaves Paris | Not at the Bastille. On the walk home she hears what the crowd does to informers. |

**Action.** B1 on Saturday and B8 on Tuesday. See "Action beats".

### The moral tests

- **Her line.** She thinks naming strangers is different. The player's target lead tests whether her line can grow to cover people outside her street.
- **The player's line.** The player can name her: to the inspector (he only laughs), or to the militia on Tuesday, which is the one place it hurts her.
- **The ribbon.** Whether to tell her to take it off, and whether that is kindness or politics.

### Rumors

- "The Garnier girl walks to the rue Saint-Honoré every morning." / "What does a Faubourg girl want with duchesses?" / "Wages. Like the rest of us."
- Mon (bark): "Green? That's Artois's colour now. Take it off, girl."
- Tue, only if exposed: "They say the Garnier girl sold names to the police." / "Her father worked for Réveillon. What did you expect?"

### Cold-entry lines

- Fri: "If you're here for the crates, it's the back door. Wipe your feet."
- Sun: "Don't look at me like that. You were at the ruin too."
- Mon: "Green, they said yesterday. Today it's a crime. Make up your minds."
- Tue: "Madame's leaving. Everyone with money is leaving."

### Outcomes (`out.babet`)

`protected`, `named` or `asked`; `exposed`; `job`. Epilogue for any outcome: "By August she was sewing tricolour cockades, because that was what sold. She resented every one." If exposed: "She was questioned for two days and released. The street did not forgive her. She found work across the river, where nobody knew her."

## Character 3: Colas Roussel

A sixteen-year-old who wants his father out of prison, his apprenticeship, a future, and a suit of armour from a palace, all at once. His story is the one most players will run with. It asks what a boy owes the people who paid for his future.

**Who he is.** Nicolas "Colas" Roussel, sixteen, in the third year of five as Gérard the smith's apprentice: hinges, locks, cart-tyres. His father borrowed the apprenticeship fee and is in La Force for the debt. Gérard holds the money that put Denis in prison, and both of them know it: "I was paid for five years. I'll teach him five years, if he lets me." Colas feels terrible about his father. He also wants to be a hero, and he knows that is a different thing.

**How he shows it.** He carries his hammer like a sword. He climbs on things: the fountain, the barrière gate, the cart. He won't look at his mother when she talks about money. He saves half his bread for his father. Toinot follows him everywhere, and Colas lets him, until Tuesday.

**His bread.** An apprentice is fed at his master's table. What he earns is a few sous for errands, and they go to La Force.

**Grounding.** Paris apprenticeships were contracts, often bought with a fee paid to the master. Imprisonment for debt was legal and common: a creditor could have a debtor locked up until he paid. On 13 July the city's new committee had pikes forged in quantity, and smiths across Paris worked through the night. That day the crowd also emptied the Garde-Meuble of the kings' collection of old weapons, helmets and halberds, and paraded them through the streets as if it were carnival.

### His state and decisions

- `guilt` and `glory` (0–3, starting 2 and 1). Choices that take him to his father raise guilt; choices that take him to the crowd raise glory. His rel rises for covering for him, for B2 and for going with him on Monday, and falls if the player refuses to cover for him.
- `patience`, Gérard's (3–0). Every time Colas leaves the forge in working hours without cover, −1. At 0 on Tuesday night, Gérard ends the apprenticeship: "Go and be a soldier, then." It goes back up by 1, once each, if the player brings iron for the pikes while Colas works the bellows, or tells Gérard "He's sixteen."
- `monday` (`laForce` or `gm`). The player chooses on Sunday night. If the player isn't there to choose, Colas goes to La Force if `guilt >= glory`, otherwise to the Garde-Meuble.
- `armour` and `sword`, from the Garde-Meuble. `apprentice` (`kept`, `lost`). `tue` (`front`, `heldBack`, `wounded`).

### His week

| Day | What he does | Where the player comes in |
| --- | --- | --- |
| Fri | At the forge from 7:00. At noon he means to run to La Force with his bread. | "Cover for me." Tell Gérard he went for charcoal (patience kept, and the lie is yours), refuse (he goes anyway, patience −1), or go with him and see the gate. |
| Sat | The forge. At night, bread for his father. | B2: bread through the bars, 20:00–22:00. |
| Sun | Slips off at 14:00 to the Palais-Royal (patience −1). Sees the Royal-Allemand charge. At night, at the burning of the Barrière du Trône. | 21:00–22:00, at his door: "Tomorrow. La Force or the Garde-Meuble?" The player chooses where he goes. |
| Mon | Dawn: the tocsin. Morning: pikes at the forge, if Gérard has iron. 11:00–15:00: the choice. Evening: home. | B4 or B5. The evening scene (see Denis). B6, if Babet named him. |
| Tue | Goes to the Bastille from 12:00. Sends Toinot home: "This isn't for kids." Denis follows him. | At the Place before the story mission starts, the player can tell him "Stay back" or "Go on". |

**Action.** B2, B4 or B5, and B6 if he is named. See "Action beats".

**Tuesday.** Colas appears like Lucie in batch one: a named NPC in the crowd at the Place, outside the story mission's own crowd. He gets no line inside `bastilleMission`. His result is settled when the Bastille falls (in the mission, or offstage at 17:20), from his state:

- `heldBack` if the player said "Stay back" and `rel >= 2`, or if his glory is under 3, because then Denis keeps up with him. He sulks, whole.
- `wounded` if `glory >= 3` and the player said "Go on". A cut arm, not more.
- Otherwise `front`: he gives his father the slip and is in the courtyard when it falls.

### The moral tests

- **The lie to Gérard.** A small dishonesty for a good reason, on Friday, before anything is political.
- **Monday's fork.** His father or the armour. Whichever the player picks, the other happens without Colas.
- **Tuesday.** Whether to send a sixteen-year-old forward.

### Rumors

- "Gérard's boy climbed the barrière gate last night." / "He'll break his neck before he finishes his time."
- After B5: "The Roussel boy has a king's armour on his back." / "And no shirt under it."
- After B4: "They opened La Force. The debtors walked out into the street." / "And the debts?" / "Walked out with them."

### Cold-entry lines

- Fri: "You're the joiner. Can you lie to a smith?"
- Sat: "Bread for my father. Don't ask."
- Sun: "Did you see the horses? I saw them."
- Mon: "Today they open everything."
- Tue: "Go home, Toinot."

### Outcomes (`out.colas`)

`monday`, `armour`, `apprentice`, `tue`. Epilogue: "In 1792 he volunteered for the army." If `apprentice` is `kept`: "...after Gérard had signed his papers as a locksmith." If `lost`: "...without finishing his time." Mark both invented.

## Character 4: Denis Roussel

A craftsman in prison for a debt he took on because the rich didn't pay theirs. His story asks what freedom is worth when the debt walks out of prison with you.

**Who he is.** Denis Roussel, about forty-five, a carriage-trimmer: the velvet, braid and fringe inside a nobleman's coach. For two years a comtesse in the rue de Grenelle has owed him for the finest coach he ever trimmed. Counting on that money, he borrowed Colas's apprenticeship fee on a signed note. The comtesse never paid, the lender had him arrested, and he has been in La Force since May.

**How he shows it.** At the wicket he asks about Colas before anything else: "Is he working? Tell me he's working." He keeps a scrap of gold braid from the comtesse's coach in his pocket and turns it in his fingers. "The best work I ever did, and I'm in here for it."

**His bread.** In prison, what the creditor pays the jailer for his food, and what Colas brings. At home, nothing until he can work.

**Grounding.** La Force became a prison in 1780, and most of its prisoners were insolvent debtors. On 13 July 1789 a crowd freed them; among them was the Earl of Massereene, an Irish peer held for debt in Paris for almost twenty years. Imprisonment for debt was suppressed by the Revolution from 1793 to 1797, then brought back, and only abolished in 1867. Under the rules of the period, the creditor paid for the debtor's food in prison (check that this held in 1789 before the history card states it).

### His state and decisions

- `free`, `freedBy` (`crowd`, `jb`, `colas`), `fed` (the days Colas or the player brought bread), `carriage` (`stripped`, `stopped`, `paid`, `none`), `home` (`withColas`, `noColas`).
- **He is always freed on Monday.** The crowd opens La Force whether or not the player or Colas is there: B4 if the player goes, offstage at 13:00 if not. Freedom does not cancel the debt, and every line of his after Monday knows it.
- **Monday night: the comtesse's coach (B7).** He goes to the rue de Grenelle to be paid. Her coach is being loaded to leave Paris. Unpaid, he means to take back his work: cut out the velvet and braid he put in. The player can help him strip it, stop him, or talk the steward into paying him something. Offstage default: `stripped` if `rel >= 1` or Colas is with him, otherwise `none` (he stands in the street and watches it go).
- **Tuesday.** He follows Colas to the Bastille, the man freed by the crowd now in the crowd to keep his son out of it. He keeps up with Colas unless Colas's glory has reached 3, and while he is with him, Colas is `heldBack`.

### His week

| Day | Where | What happens |
| --- | --- | --- |
| Fri | La Force wicket, 11:00–13:00 | Families may talk through the wicket for a sou. If Colas goes at noon, he is here. |
| Sat | La Force | B2 at night: bread through the bars. |
| Sun | La Force | The prisoners watch the glow of the burning barrières from the windows. |
| Mon | La Force until freed; home by evening; the rue de Grenelle 19:00–21:00 | The homecoming scene, then B7. |
| Tue | Following Colas | At the Place from 13:00. |

**The homecoming, Monday evening.** It plays when the player next passes the Roussel shop after Denis is home:

- **If Colas went to La Force:** Colas walked him home, and the player came with them. Marie-Jeanne holds the door; nobody speaks until Denis says, "So. The debt walked out with me."
- **If Colas went to the Garde-Meuble:** Denis is at the table when Colas comes in at dusk in a breastplate. Denis looks at him for a long time. "Take that off before your mother sees it." She has already seen it.

**Action.** B2 and B7. See "Action beats".

### The moral tests

- **Whose velvet is it?** The coach is the comtesse's; the work is Denis's and was never paid for. The crowd's idea of a just price, applied by a craftsman to his own work.
- **The thief at La Force.** In B4, a man in the criminal wing begs the player to open his door too.

### Rumors

- "Roussel the trimmer's out of La Force." / "And his creditor's in a temper."
- "They're stripping a comtesse's coach in the rue de Grenelle." / "Whose velvet is it, though?"

### Cold-entry lines

- Fri, at the wicket: "If you see my boy, tell him to stay at the forge."
- Mon evening: "Free. Free and owing."
- Tue: "Where he goes, I go. Somebody has to."

### Outcomes (`out.denis`)

`freedBy`, `carriage`, `home`. Epilogue: "Imprisonment for debt was abolished in 1793 and came back in 1797. By then Denis had paid every sou." If `carriage` is `stripped`, add: "The comtesse's coach reached Brussels with bare walls." Mark both invented.

## Character 5: Marie-Jeanne Roussel

The woman who keeps the shop open while her husband is in prison and her son is in the street. Hers is the view from the doorway: she wants Denis out legally, because a crowd can open a door but it can't close a debt. She is also the backbone lesson in person: most people weren't there.

**Who she is.** Marie-Jeanne Roussel, about forty. She keeps the trimming shop half open, selling braid, buttons and fringe at a loss. Babet's mistress buys it cheap and Babet carries it west each morning, so the two know each other well. She pawns what she can at the Mont-de-Piété in the rue des Blancs-Manteaux, a few streets from La Force.

**How she shows it.** The shutters are half down. She keeps her pawn tickets in the cash box, in order, and counts them when she is worried. She won't let Colas see her cry, and he won't look at her when she talks about money.

**Her bread.** The shop's takings, the pawn tickets and sewing taken in. It feeds three, badly.

**Grounding.** The Mont-de-Piété, the city's pawn bank, opened in 1777 and was where working Paris turned coats, tools and sheets into bread money. A creditor could release a debtor by agreement, often in exchange for his goods.

### Her state and decisions

- `stock` (3–0), `creditor` (`signed`, `refused`), `atForce`.
- **Saturday, 15:00–17:00: the creditor's offer.** The lender's man comes to the shop. Sign over the stock and the lease by Monday, and Denis is released properly on Tuesday. The player can be there and advise: "Sign" or "Wait". Without advice she decides at night: `refused` if `stock >= 2`, otherwise `signed`.
- **The irony is the point.** On Monday the crowd frees Denis anyway. If she signed, she gave up the shop for nothing. If she refused, Denis is free but still owing. Neither answer is wrong, and the game says neither.
- **Monday.** She is at the La Force gate from 11:00 whichever way Colas went: "I'll be there when it happens. Somebody sensible has to be."
- **Tuesday.** She stays at the shop door all day. If the player passes, she asks for news of Colas and Denis. She is the one waiting, like most of Paris.

### Her week

| Day | Where | What happens |
| --- | --- | --- |
| Fri | The shop from 7:00; the Mont-de-Piété at 15:00 | Sells braid to Babet at 7:00. Pawns Denis's good coat. |
| Sat | The shop | The creditor's man, 15:00–17:00. |
| Sun | Sainte-Marguerite in the morning; the shop | Tries to keep Colas home after Mass, and fails. |
| Mon | The La Force gate, 11:00–15:00; home | Present at B4. B6 at the shop if Babet named her. |
| Tue | The shop door | Waiting. |

**Action.** None of her own. She is present at B4 and, if named, at B6.

### The moral tests

- **Sign or wait.** The law's slow way out, or a gamble on the comtesse's money and the crowd.
- **Her son.** Whether to back her when she tries to keep Colas home on Sunday and Monday.

### Rumors

- "Marie-Jeanne Roussel pawned her husband's coat." / "And his Sunday shoes."
- "The creditor's man was at the Roussel shop." / "Crows don't wait for the funeral."

### Cold-entry lines

- Fri: "We're open. Half open. Braid, buttons, fringe. Cheap."
- Sat: "Sign or wait. You tell me, joiner."
- Mon: "Where is he? Where's my son?"
- Tue: "I'll be here when they come back."

### Outcomes (`out.mj`)

`creditor`, `atForce`. Epilogue for `signed`: "The shop became a cockade-maker's that autumn, and she sewed there." For `refused`: "In August the creditor's man came back with new papers." Mark both invented.

## Action beats

Eight beats put Sneak, Chase, Strike, Rally and Carry into these stories, so a player following any one thread meets some action. Three are conditional (B3, B6, B7's broker option), and Monday's B4 and B5 exclude each other.

| # | When | Story | Kind | The player | If it goes wrong |
| --- | --- | --- | --- | --- | --- |
| B1 | Sat 14:00–16:00 | Babet | Chase | Runs down the boy who snatches the bandbox on the Pont Royal | Hat lost; Babet docked two days' pay |
| B2 | Sat 20:00–22:00 | Colas, Denis | Sneak escort | Gets Colas to La Force's side window past the Watch | Bread confiscated; patience −1 |
| B3 | Mon 9:00–10:30 | The inspector | Talk, fight or run | Faces Barnabé's two comrades in the ruin | The Lyonnais ask about a joiner all week |
| B4 | Mon 11:00–15:00 | Colas, Denis, Marie-Jeanne | Smash and choose | Breaks the La Force gate with the crowd; decides about the thief | The crowd breaks it without you |
| B5 | Mon 11:00–15:00 | Colas | Carry | Raids the Garde-Meuble (see the next section) | Colas comes out with only a helmet |
| B6 | By target | The target, if Babet named them | Fight and rally | Stops two men of the Watch | See "What naming the target does" |
| B7 | Mon 19:00–21:00 | Denis | Hold or broker | Keeps the comtesse's lackeys off Denis, or gets him paid | The coach leaves with his work |
| B8 | Tue 8:00–10:00 | Babet | Sneak or talk escort | Gets Babet through the barricades before her mistress leaves | The shop is nailed shut; no pay |

### Rules for all eight

- **Batch-one rules hold:** the culprit rule, soldiers stay soldiers, no killing and no blood, never a dead end, cast missions only.
- **One new step type, `ST_.flee({ from, time, onCaught, onLost })`:** pursuers run at about 8.6 against the player's 9.4. Break their line of sight for 6 seconds, or get 60 m clear, to lose them. Caught means shoved down and robbed of a sou, never more.
- **`ST_.hold` gains `protect`:** grabbers go for an NPC instead of items, and anyone who lays hands on him is a culprit (B7).

### B1 · The bandbox

- **Trigger.** After the Saturday crate shift, the mistress sends a crate and a bandbox to a comtesse in the rue de Grenelle. The player carries the crate (`ST_.carry`, `spd` 4.0); Babet carries the bandbox.
- **The snatch.** On the Pont Royal a boy grabs the bandbox and runs: `culprit`, then `ST_.chase`. Babet: "Leave it! It's a year of my wages!" The player may let it go.
- **The hôtel.** In the courtyard, a coach is being prepared. The coachman: "Roussel's work, that braid. Best trimmer in the Faubourg, and he's in La Force for it." This sets up B7 for players who never met Denis.
- **Result.** Caught: the steward tips 2 sous and says Madame leaves before the week is out; Babet `rel` +1. Lost: Babet is docked two days' pay; `rel` −1.

### B2 · Bread through the bars

- **Choice at the start.** Pay the turnkey a sou at the wicket (no sneaking, but he keeps half the loaf: show it), or go round to the side lane where the debtors' ground-floor windows give onto the street.
- **Sneak.** `ST_.sneak({ to: window, escort: colas, patrols })` with one or two Watch cones. Seen: an alarm, then `ST_.flee`.
- **Result.** Success: Denis's hand through the bars, `fed` + today, Colas's `guilt` −1. Failure: the bread is taken, Colas is out after dark, and Gérard hears of it: patience −1.

### B3 · The ruin, Monday morning

- **Only if** the player named Barnabé and he was taken. Two of his comrades are waiting where the inspector should be: "You were seen coming here. Twice."
- **Talk.** Deny it. They believe you if `G.aura >= 30`, or if Colas or Catherine is warm and vouches. **Fight.** They lay hands first, so they are culprits. **Run.** `ST_.flee`.
- **Result.** `faced`, `fought` or `fled`. Unless talked down, a rumor follows: "The Lyonnais are asking about a joiner."

### B4 · La Force

- **The gate.** The crowd gathers in the rue du Roi-de-Sicile. `ST_.smash` with `addBreakable({ kind: 'door', crowd: true, hp: 8 })`, built like the Abbaye door. Marie-Jeanne is at the front of the women.
- **The yard.** No interior: the gate opens onto a walled yard, built as a small fenced exterior. Debtors come out blinking. Colas finds Denis, or the player does.
- **The thief.** At a barred window of the criminal wing a man begs: "I took a coat in January. A coat! Let me out too." The crowd frees debtors only. Open his door (a second breakable the crowd won't help with; jeers of "Thief-lover!"; Heat 1) or leave him. Nobody tells the player which is right.
- **Offstage.** At 13:00 the crowd opens the gate; `freedBy = 'crowd'`.
- **Card.** "What really happened: La Force, 13 July" (see the debrief section).

### B5 · The Garde-Meuble

See the next section.

### B6 · The Watch

- **Only if** Babet named the target. Two men of the Watch (`mkSol('guet', …)`) come to take the target from the place and hour in the table under "What naming the target does".
- **Rally.** Three or more followers within 10 m and the Watch back off: "Not worth it. Not this week." **Strike.** They are soldiers: `hitSoldier` and Heat, as now, but they let go.
- **Result.** `escaped` if stopped. The target never learns who named them unless Babet is exposed on Tuesday.

### B7 · The comtesse's coach

- **The courtyard in the rue de Grenelle.** Lackeys are loading the coach Denis trimmed. Denis climbs in with a knife to cut out his velvet and braid. The steward shouts for the Watch, which does not come. A crowd of servants and passers-by gathers.
- **Help him.** `ST_.hold({ protect: denis, time: 40 })`. Lackeys who grab Denis are culprits. `stripped`.
- **Stop him.** "They'll put you back in La Force." `none`. Denis `rel` −1, Marie-Jeanne `rel` +1.
- **Broker.** Talk to the steward. With `G.aura >= 35`, or three followers present, he pays Denis a quarter of the bill. `paid`.
- The coach leaves either way. Saturday's bandbox is on its roof.

### B8 · Past the barricades

- **Trigger.** Tuesday at 8:00 Babet must reach the shop before 10:00, when her mistress leaves Paris, to collect three days' pay. The player can go with her.
- **The city in arms.** Militia pickets stop passers at the rue Saint-Antoine and the Grève: `ST_.sneak` with two picket cones, or talk through one picket (`G.aura >= 30`; the Abbé's batch-one perk also works here). If she still wears green, a picket crowd jeers her as Artois's girl: Rally calms it, Strike makes it worse.
- **Result.** On time: she gets her pay and watches her mistress drive off in a coach full of bandboxes, "to Brussels, or Turin. She doesn't know." Late: the shutters are nailed shut.

## The Garde-Meuble and the new places

The Garde-Meuble is the batch's one big build: a separate interior set, in the pattern of the nave, full of things the player can pick up and carry out. It is the "everything moves" moment, and it is grounded. On Monday 13 July the crowd came out of the Garde-Meuble with the kings' collection of old weapons, helmets and halberds, and paraded them like carnival. Two small cannons given to Louis XIV by the King of Siam in 1686 were kept there and may have been used at the Bastille.

**What was not there.** The crown jewels moved to the Garde-Meuble only after the King came to Paris in October 1789, and were stolen from it in 1792. There are no jewels in this set. The history card can say so, because players will look for them.

### The set

- **Placement.** `GM = { x: 0, z: −700 }`, or any spot outside the walls and at least 120 m from the attic (236, −640) and the nave (−236, −660). Build it in `buildGM()` on first entry.
- **Code.** Copy the nave: `enterGM()`, `leaveGM()`, `exitGM()`, `gmBounds()`, a camera that stays under the ceiling, `GM_OK = ['gm']`, and `indoors()` covering it. Enter through the door on the square, about (−282, −10.5), only between 11:00 and 15:00 on Monday. Before and after, the door is shut: "The King's furniture is not for you." / "There's nothing left."
- **Layout.** A stair hall, then two long galleries lit by tall windows on the square side. The arms gallery has racks of halberds and pikes, swords on hooks, helmets and breastplates on stands, two suits of armour, and the two little cannons on their carriages at the far end. The furniture gallery has tapestries on the walls, chairs and stools, a few framed pictures, chests and a chandelier.
- **People.** Up to 10 looters inside, made like `naveFolk`, carrying things out and despawning at the door. A man tries on a breastplate. A woman goes by with a tapestry over her shoulder. Someone swings a halberd at the chandelier. A clerk stands on a chair with a ledger, shouting "Sign for it, citizens!" He writes down what goes out, never who takes it.

### Props

| Prop | Weight | How it is carried | What it is for |
| --- | --- | --- | --- |
| Antique sword | 1 | One hand | `G.weapon = 2`: a real saber (see below). Counts as arms. |
| Halberd | 2 | One person | Given to a follower (`PROP.halberd`). Arms. |
| Helmet, breastplate | 1, 3 | Worn | Colas puts them on. |
| Silver candlestick | 1 | One hand | Sells for 4. In the culprit's sack. |
| Chair | 2 | One person | Sells for 3. |
| Framed picture | 2 | One person | Sells for 5. |
| Rolled tapestry | 3 | One person, no sprint | Sells for 6. |
| The Siamese cannon | 6 | A team of three | Goes to the Bastille. |

- **Carrying.** Use picks a prop up when the hands are empty and drops it again; Strike also drops it. Speed is `4.6 − 0.5 × weight`, never below 2.2. From weight 3 there is no sprint. Extend `ST_.carry` or write a small `carryProp` beside it.
- **Everything moves.** Light props (weight 1–2) that the player runs into are shoved and spun, then settle: a velocity, friction and a resting angle, no physics engine. The chandelier is a breakable that drops in a puff of dust.
- **The team carry.** The cannon moves only with the player plus two helpers within 3 m, at 2.4 m/s for everyone. Inside the set, Rally makes up to three looters lend a hand for the cannon only. Colas, if there, is always one of them: it is his idea. "For the Bastille!"
- **The culprit.** A man stuffs candlesticks into a sack: `culprit`. Strike him and he drops it.
- **Out the door.** A carried prop reappears in the player's hands on the square. Arms carried out raise Aura quietly, +3 each and +9 at most: the crowd cheers. The cannon on the square is taken over by the crowd ("The King of Siam's cannon is going east!") and sets `G.cast.gmCannon`. On Tuesday a third small cannon stands with the two at the Bastille (`LOC.canL`, `LOC.canR`): a prop placed before the story mission starts, with no collision on its paths.
- **Selling.** At the old-clothes stalls by the Pilori des Halles, a dealer buys anything that isn't arms, at the prices above, twice at most. On the second sale someone shouts "Thief!": `crime('theft')`, Heat +1, Aura −5 quietly. Rumor: "Someone's selling the King's chairs at the Halles." / "Then the King can buy them back."
- **Offstage.** If Colas went without the player, he comes back with the helmet and, on `castRand('gm-armour') < .6`, the breastplate. `glory` +1.

**The saber.** `PROP.saber` is already built and drawn (prop 6 in `drawPerson`), so the Garde-Meuble sword can be a real steel blade. Change the hand-prop line in the update loop to `P.prop = G.flags.armed ? PROP.musket : G.weapon === 2 ? PROP.saber : G.weapon ? PROP.pike : PROP.club`. Make the `pikes` mission keep a saber (`G.weapon = G.weapon || 1` in its `onDone`), and give Gérard one line when the player carries one: "A cavalry blade? Where does a joiner get one of those?"

### New places

Add these to `LOC`. Positions are approximate: check `RESV`, `NOGO` and the street map, and move them to the nearest free façade.

| Key | Place | About | District |
| --- | --- | --- | --- |
| `ruin` | The burnt Réveillon works, rue de Montreuil: charred walls with no roof (reuse the burnt barrière code), rubble piles, musket-ball marks in the plaster, and a `streetSign('Rue de Montreuil', …)` | North of the Faubourg street, east of the rue de Charonne, (285, −20) | Faubourg Saint-Antoine |
| `babetHome` | Babet's door, with the graffiti she scrubs | Beside the ruin | Faubourg Saint-Antoine |
| `rousselShop` | The Roussel trimming shop, shutters half down, sign PASSEMENTERIE | A few doors east of Gérard's forge (203.4, 28.2) | Faubourg Saint-Antoine |
| `laForce` | La Force: the gate, a walled yard, side-lane windows for B2 | North of the rue Saint-Antoine, (100, −14) | The Marais |
| `montDePiete` | Batch one's Mont-de-Piété prompt, rue des Blancs-Manteaux: reuse it, don't build a second | Batch one's spot, near (80, −30) | The Marais |
| `milliner` | The milliner's shop, sign MARCHANDE DE MODES, with a back door for the crate job | North side of the rue Saint-Honoré, between x −230 and −175 | Saint-Honoré |
| `comtesse` | The comtesse's hôtel, rue de Grenelle: a gate and a courtyard with a coach | Near the Rue du Bac sign, (−180, 165) | Faubourg Saint-Germain |
| `gmDoor` | The Garde-Meuble door | (−282, −10.5), facing the square | Place Louis XV |
| `fripier` | Old-clothes stalls | By the Pilori des Halles, (−34.5, −18) | Les Halles |
| `militiaPost` | The Faubourg's militia post, Tuesday evening only | By the fountain, (220, 5) | Faubourg Saint-Antoine |

## Where the lives cross

Every day has at least one crossing, and on Monday all five stories are in play at once. A player who follows one character still runs into the others, and into batch one.

*Diagram: Monday is the day all five stories meet (crossing map · 5 lives by 5 days, 5 crossings)*

The five crossings in the drawing come first in the table; the rest tie batch two to batch one and to the existing game.

| # | When | Who | What happens | Why it matters |
| --- | --- | --- | --- | --- |
| 1 | Fri 7:00 | Babet, Marie-Jeanne | Babet buys Roussel braid for her mistress on her way west | Babet knows the Roussels, so a lead pointing at Colas or his mother points at her own street |
| 2 | Sat 20:00 | Colas, Denis | B2: bread through the bars | Colas's guilt as one night's work |
| 3 | Sun 9:00 | Babet, the inspector | She leaves the ruin as the player arrives. Neither says anything. | The player learns Babet informs before anyone says it |
| 4 | Mon 11:00–15:00 | Colas, Denis, Marie-Jeanne | La Force | The family is together only if the player picks La Force |
| 5 | Tue 13:00 | Colas, Denis | The Place de la Bastille | The father follows the son into the crowd |
| 6 | Sun | Babet, Lucie | Babet sells Lucie the shop's ribbon offcuts for cockades | Two seventeen-year-old needlewomen, the same crisis, opposite answers |
| 7 | Sat, Mon | Babet, Denis | The comtesse who owes Denis is the customer in B1; the bandbox rides on the coach in B7 | Two trades ruined by the same unpaid accounts |
| 8 | Sun | The inspector, Maître Brune | "Brune thinks every man in that garden is mine. Half of them are." | Ties the thread to the existing print-shop job |
| 9 | Sun–Mon | The target and any batch-one character | The target lead | Batch one's people become batch two's stakes |
| 10 | Any day | Colas, the Abbé | In `talkAbbe`, once the player has met Colas: "Roussel's boy? I baptised him. Is he still at Gérard's?" | The Abbé's old parish, in one line |

One more small crossing, at batch one's Mont-de-Piété: when Lucie pawns Catherine's buckles on Sunday, the clerk says, "The Roussel woman was in on Friday with a man's good coat."

## Monday the 13th, and missing a core event

Monday is overloaded on purpose. Nobody can do everything that happens that day, and that is the lesson of the day: Paris armed itself in a dozen places at once.

### What competes on Monday

| Time | Batch two | Batch one |
| --- | --- | --- |
| Dawn |  | A6, Saint-Lazare (the Abbé) |
| 8:00–11:00 | Babet's dilemma, at her home |  |
| 9:00–10:30 | B3 at the ruin, or the inspector's one minute | A5 from 10:00 (Antoine) |
| 11:00–15:00 | B4 La Force **or** B5 the Garde-Meuble |  |
| 15:00–18:00 |  | A3 (Angélique) |
| 16:00–19:00 | B6, only if Babet named the target |  |
| 19:00–21:00 | The Châtelet (the last chance to name the target) **or** B7 (Denis's coach) |  |

### The fork

- On Sunday night Colas asks the player: "Tomorrow. La Force or the Garde-Meuble?" The answer sets `colas.monday`.
- Starting either B4 or B5 closes the other one offstage. Both events still happen: the crowd opens La Force at 13:00 and empties the Garde-Meuble by 15:00, whether or not the player or Colas is there.
- If the player never answered, Colas chooses by `guilt >= glory`. If the player turns up at the other place anyway, Colas isn't there, and a bystander says where he went.
- Monday evening is a second fork. Being at B7 means missing the Châtelet, and missing the Châtelet counts as "Say nothing". Absence is an answer.

### Missing a core event

Batch one built the missed-Bastille path (`G.flags.missedBastille`, `bastilleFallsOffstage()` at 17:20, Toinot's rule). Batch two adds one more door into it, and no new logic.

- **Tuesday, 15:00–16:15, at the Roussel shop.** If the player passes before the forced march, Marie-Jeanne asks: "Stay with me. Please. Somebody has to wait." Staying is the player's explicit choice, exactly like batch one's: it takes the missed-Bastille path.
- **What the player gets for staying.** The doorway view of the 14th: the cannon heard from the shop, smoke over the roofs, neighbours running past with news that contradicts itself. Then batch one's runner, or Colas himself, comes back. A player who stays learns, without a word of explanation, that most of Paris was not there.
- **Nothing else in batch two pulls a player away from the Bastille.** B8 ends by 10:00. Colas and Denis go to the Bastille themselves, so following them leads to it.

## Debrief, epilogue and history notes

The debrief changes in three places: the five join "People of your quarter", six new history cards become reachable, and the list of invented things grows. No new debrief question; batch one's questions already ask what the player did and why.

### People of your quarter

Add the five to batch one's section, met characters only (`met[id]`), within batch one's epilogue cap. The informer thread is shown only through deeds, in plain words, with no verdict:

- "You gave the inspector Barnabé Lagrange's name." / "You gave the inspector nothing."
- "You named \[the target's first name\] on Monday night." (from the cast id, never the typed text)
- "You burned the inspector's book." / "You took the inspector's book." / "You gave the militia Babet's name."
- "You helped break open La Force." / "You carried the King of Siam's cannon out of the Garde-Meuble."

### New "What really happened" cards

Each plays once, after its beat, the way the Abbaye card does today.

| Card | Plays after | What it says |
| --- | --- | --- |
| Réveillon's, April 1789 | The first visit to the ruin | The 27–28 April riot over a rumor about wages: about 300 worked there; the factory and house were sacked and burned; the troops fired. The death toll is disputed: 25 is the figure most often quoted, the official report counted 71 killed, wounded or detained, and some estimates run past a hundred. |
| Mouches | The first meeting with the inspector | The Paris police since 1667, its inspectors and paid informers. The Lieutenant General resigned within days of the 14th. Pierre Manuel later printed names from the police archives, though he had once informed himself. |
| Green, then not | Sunday evening, if the player met Babet | Desmoulins's green of 12 July, dropped within a day because it was Artois's colour. |
| La Force, 13 July | B4, or Monday evening | A prison for debtors since 1780, opened by the crowd on the 13th. The Earl of Massereene walked out after nearly twenty years. Imprisonment for debt was suppressed from 1793 to 1797 and abolished in 1867. |
| The Garde-Meuble, 13 July | B5, or Monday evening | Old weapons, helmets and halberds paraded like carnival. The Siamese cannons may have been used at the Bastille. The crown jewels were not there yet: they arrived after October 1789 and were stolen in 1792. |
| The milliners | B1 or B8 | A women's guild from 1776 to 1791, dressing the court. When the court's people left Paris, their trade went with them. |

### What we made up

Add to the debrief's list of inventions: Inspector Vasseur, Babet Garnier, the Roussels, Barnabé Lagrange and the comtesse are invented, and so is every epilogue line marked invented in this brief, including the Champ de Mars in 1791. The events they move through are real: Réveillon's, La Force, the Garde-Meuble, the green cockade, the police and its informers.

### Teacher card

Add one line: "Ask who gave names to the inspector, and who gave names to the militia on Tuesday. Many players do one or the other, and a few do both."

## Drawing the player in

Playtesting showed players getting lost in the empty middle of the map and missing the day. Every beat in this batch needs a way in that a wandering player will notice, and the batch should pull players through the empty districts, not add to the busy ones.

### Pins for jobs and history, never for people

Jobs and real events go on the pocket map like the existing ones, with their hours. A character's own beats never get a pin.

| Pin | Where | Days and hours | Label |
| --- | --- | --- | --- |
| The crate job | The milliner, Saint-Honoré | Fri–Sat, hires until 9:30 | "A milliner needs a joiner: crates (13 sous)" |
| The rubble job | The Réveillon ruin, Faubourg | Sat–Sun, 8:00–11:00 | "Clearing Réveillon's burnt works (6 sous)" |
| La Force | The Marais | Mon 11:00–15:00 | "The crowd at La Force" |
| The Garde-Meuble | Place Louis XV | Mon 11:00–15:00 | "The Garde-Meuble is open" |

### Runners and requests

Use batch one's invitations (`INVITES`, Toinot as runner) when the player is not near:

- **Sat 18:00:** "Colas says tonight, after dark, behind the forge. Bring bread if you have any." (B2)
- **Sun 21:00:** if the player isn't home, Toinot brings Colas's question: "La Force or the Garde-Meuble? He wants your answer."
- **Mon 19:00:** if Babet has met the player, she asks at her door, or Toinot brings it: "The Garnier girl wants someone to walk her across Paris in the morning." (B8)

### Pulls in the street

- **Monday morning, the Garde-Meuble.** From 10:30, groups of men stream west along the rue Saint-Honoré and the quays, and barks in the Palais-Royal, Les Halles and Saint-Honoré say "To the Garde-Meuble!" From noon, people in old helmets with halberds walk back east, parading like carnival. Following either stream leads somewhere.
- **Monday, La Force.** From 10:30 a crowd of women gathers on the rue Saint-Antoine. The battering at the gate can be heard from about 60 m.
- **Monday evening, B7.** A rumor at 19:00 in the Faubourg Saint-Antoine and the Faubourg Saint-Germain: "Roussel's gone to the rue de Grenelle to get paid. With a knife."

### Walking west with Babet

On Friday and Saturday at 7:30 Babet leaves her door with her bandbox. If the player talks to her, she walks him to the shop: a follow step along the rue Saint-Antoine, past the Hôtel de Ville and the Grand Châtelet, and along the rue Saint-Honoré, passing both hurdy-gurdy corners. Four or five lines on the way, each about a landmark they pass ("That's the Châtelet. Don't get taken there."). This is how a new player learns the route west. On Friday, the shop's delivery cart gives him a ride back east at 13:15.

### Spreading the batch

| District | What batch two adds | Notes |
| --- | --- | --- |
| Faubourg Saint-Antoine | The ruin, the Roussel shop, Babet's door, the militia post | Already the busiest. These belong there; keep them within about 60 m of each other so they read as one street. |
| The Marais | La Force (and batch one's Mont-de-Piété) | Nearly empty before |
| Old Paris | The inspector's Monday meeting at the Châtelet |  |
| Saint-Honoré | The milliner | Empty before |
| The Louvre or the Quays | Barnabé at the Port Saint-Nicolas | Empty before; check `districtAt()` for which |
| Les Halles | The old-clothes dealers |  |
| Place Louis XV | The Garde-Meuble |  |
| Faubourg Saint-Germain | The comtesse's hôtel |  |

Still empty after this batch: the Champs-Élysées, most of the Northern Faubourgs, the Boulevards and the Invalides outside its morning. Leave them for batch three.

## Build order, checkpoints and playtest

Build in ten steps with four hard stops. At each checkpoint, stop, report what you built and what you tested, and wait for approval before going on.

1. Save this brief as `docs/cast-batch-2.md`. Confirm batch one is merged and its playtest table passes.
2. The fixes and the places: `indoors()`, then every new `LOC` place with its building, sign and door.

   **Checkpoint 1.** Walk to every new place. Frame rate unchanged on low graphics. Old save codes load.
3. The five `CAST` entries, `castInit` deep-fill, `NAMES` and the `learnName` calls. The crate job and the rubble job.
4. The name field, `matchName` and the outcome table. Add a developer command, `__nameTest()`, that runs a fixed list of inputs (misspellings, accents, hyphens, a shared first name, an unlearned name, an empty string, "Marie Jeanne" typed with a space, and "Jeanne" and "Roussel" alone) and prints the resulting ids.

   **Checkpoint 2.** `__nameTest()` passes. Type a test string, then search the save code and the page for it: it must not appear anywhere. Test the field on a phone.
5. The informer thread: the meetings, `LEADS`, Barnabé, the target lock, Babet's hint and dilemma, the forge list, the notebook and the militia post.
6. The Roussels' non-action beats: "Cover for me", the creditor's offer, the homecoming, Marie-Jeanne's Tuesday door.

   **Checkpoint 3.** Play the week twice: once as an informer, once never meeting the inspector. Force different `rel` values and check the target lock picks each eligible target. Check `jumpDay` for every day.
7. Action beats B1–B4 and B6–B8, with `ST_.flee` and `ST_.hold`'s `protect`.
8. The Garde-Meuble: the set, props, carrying, the team carry, the culprit, selling, and the cannon on Tuesday.

   **Checkpoint 4.** Inside the set on low graphics: frame rate, the 12-prop cap, the 3-prop cap outside. Save inside the set; the code loads outside the door.
9. Rumors, barks, cold-entry lines, morning and night lines, perks.
10. The debrief: people, cards, inventions, the teacher card. Then the playtest table.

### Playtest

| Player | Check |
| --- | --- |
| Ignores everyone | Identical to batch one apart from the new pins and street crowds: the same prompts, story and frame rate, and batch one's state and outcomes untouched. The target locks to Colas at Sunday 10:30 and Babet protects him. |
| Meets Colas on Friday and Tuesday only | His Tuesday line makes sense alone. Monday resolved offstage by `guilt` and `glory`. |
| Informs on everyone | Barnabé on Sunday, B3 on Monday, the target on Monday night, Babet to the militia on Tuesday. Pay never above 15. |
| Refuses three times | Dropped. No B3. Babet decides by her default rules. |
| Lies twice | Dropped after the second lie. The typed text appears nowhere. |
| Types an insult or a classmate's name | "There's no such man in this quarter." Nothing echoed, nothing stored. |
| Each eligible target in turn | The right lead, sighting, line and B6 for each. |
| Monday fork, three ways | La Force with Colas; the Garde-Meuble with Colas; neither. Both homecoming variants play. |
| Garde-Meuble stress | Carry out 12 props, team-carry the cannon, sell twice ("Thief!"), see the cannon at the Bastille on Tuesday. |
| Stays with Marie-Jeanne on Tuesday | Batch one's missed-Bastille path runs; the doorway view plays. |
| Old saves and day codes | Pre-batch-one and batch-one codes load; each `###dayN` code works. |
| Phone | The field sits above the keyboard; game keys are off while typing. |

### Seeds for batch three

Gérard and his forge; Barnabé and the Lyonnais journeymen; the comtesse's steward; the clerk at the Mont-de-Piété; the militia corporal; a Swiss soldier of the Bastille garrison; the flour-wagon guard job.

## Sources and still to verify

Every history card in this batch rests on the pages below. Nine claims still need checking before their cards are written; until then, keep them out of the cards or mark them as uncertain.

### Still to verify

| Claim | Used in | Where to check |
| --- | --- | --- |
| The creditor paid the jailer for the debtor's food, in 1789 | Denis | Simon Castanié, *Liberté à crédit* (CNRS Éditions) |
| La Force was opened on 13 July (the Massereene page) rather than the 14th (the French La Force page) | B4, the La Force card | Hardy's journal for 13 July |
| The Lieutenant General's exact resignation date | The Mouches card | Alan Williams, *The Police of Paris, 1718–1789*; Vincent Denis, *Policiers de Paris* |
| Inspectors' posts were bought offices | The inspector | Same |
| The burnt Réveillon works still stood empty in July | The ruin | The 2024 *Annales historiques* article on the Réveillon affair |
| Whether Garde-Meuble objects were brought back | B5 | Garde-Meuble records |
| Families could talk to debtors at La Force's wicket; ground-floor windows on a side lane | B2, Denis | John Howard, *The State of the Prisons* (he visited La Force) |
| Pikes forged in quantity on 13 July | Colas | Hardy; Jacques Godechot, *The Taking of the Bastille* |
| Milliners still kept shops on the rue Saint-Honoré in 1789 (Bertin moved hers to the rue de Richelieu that year) | The milliner | Bertin biographies; the Almanach Dauphin |

### Sources

- [Réveillon riots](https://en.wikipedia.org/wiki/R%C3%A9veillon_riots), Wikipedia: the 25 dead most often quoted.
- [Fusillade in the Faubourg St. Antoine, 28 April 1789](https://www.revolution.chnm.org/d/87), Liberty, Equality, Fraternity (CHNM): troops fired; the official report's 71 killed, wounded or detained.
- [Pillage de la manufacture Réveillon](https://www.herodote.net/27_28_avril_1789-evenement-17890427.php), Hérodote: 300 workers at the Folie Titon, rue de Montreuil; a higher toll estimate.
- [L'Ancien Régime policier](https://www.laviedesidees.fr/L-ancien-regime-policier.html), La Vie des idées: inspectors since 1708; the *mouches*; Pierre Manuel as Lenoir's informer.
- [Prison de la Force](https://fr.wikipedia.org/wiki/Prison_de_la_Force), Wikipédia: a prison from 1780; most prisoners insolvent debtors; freed in July 1789.
- [Clotworthy Skeffington, 2nd Earl of Massereene](https://en.wikipedia.org/wiki/Clotworthy_Skeffington,_2nd_Earl_of_Massereene), Wikipedia: held for debt from about 1770; freed by a crowd on 13 July 1789.
- [Debtors' prison](https://en.wikipedia.org/wiki/Debtors%27_prison), Wikipedia: suppressed 1793–1797, abolished 1867.
- [Everyone to the Royal Treasury!](https://parcoursrevolution.paris.fr/en/points-of-interest/42-everyone-to-the-royal-treasury), Paris, Parcours révolutionnaire: the kings' old weapons, helmets and halberds paraded on 13 July.
- [Siamese cannon](https://www.metmuseum.org/art/collection/search/699578), The Metropolitan Museum of Art: given to Louis XIV by Phra Narai's embassy; stored at the Garde-Meuble; may have been used at the Bastille.
- [Le plus grand cambriolage de l'Histoire de France](https://www.pariszigzag.fr/?p=60586), Paris ZigZag: the Garde-Meuble in the building from 1772; the crown jewels there only from October 1789; the 1792 theft.
- [Marchande de modes](https://en.wikipedia.org/wiki/Marchande_de_modes), Wikipedia: the guild from 1776 to 1791, Rose Bertin at its head.
- [Cockade of France](https://en.wikipedia.org/wiki/Cockade_of_France), Wikipedia: Desmoulins's green, dropped after a day as Artois's colour.
- [Champ de Mars massacre](https://en.wikipedia.org/wiki/Champ_de_Mars_massacre), Wikipedia: 17 July 1791; the National Guard fired; 12 to 50 dead.
