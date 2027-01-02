# ScatoloneQuintet

Card database for the **Scatolone**, the *Magic: The Gathering* cube played at
our club. Every card Scryfall knows about has an entry here: whether it made the
cube (a rating), whether it is set aside (a status), and what it does in play
(its effect tags). All of it is plain JSON tracked in git.

The images are not in the repository. They are downloaded from
[Scryfall](https://scryfall.com), kept locally and can be rebuilt at any time,
as can the cube report. Both the downloading and the tagging
are done by [ScatoloneDownloader](https://github.com/Calafan/ScatoloneDownloader).

## Repository layout

```
ScatoloneQuintet/
├── docs/
│   └── ratings/              tracked: how cards are rated, in Italian
├── metadata/                 tracked: the source of truth
│   ├── pool.json             rating 3–5, the cube itself
│   ├── bench.json            rating 2, cut but only just: the bench
│   ├── fringe.json           rating 1, evaluated and rejected
│   └── unrated.json          rating 0, the rest of the library
├── snapshot/                 tracked: the cube as it was at the last tag
│   ├── cube-list.txt         every card in it, written by make-list
│   └── Cubo_Analysis.*       its statistics (.md and .html), written by report
└── Source/                   not tracked: card images, <year>/<set>/<card>.png
```

A card lives in exactly one tier file, chosen by its rating, so the file edited
day to day stays small and a diff shows only what changed. The tagger also
writes `metadata/review-log.jsonl`, a history of every save that records what
the automatic classifier proposed and what the reviewer kept.

**The metadata plus Scryfall is enough to rebuild everything.** If the images
are lost, `restore` downloads them again from the entries here, printing by
printing. No rating, status or tag exists only inside an image file.

Each version of the cube is a git tag, such as `2027-beta`. The files in
`snapshot/` are always the same and are written again just before a tag, so the
difference between two tags is the list of cards that came in and went out.
Between two tags they are behind `metadata/`.

## Ratings

| Rating | Meaning | File | In the report |
|---|---|---|---|
| 0 | not evaluated yet | `unrated.json` | no |
| 1 | rejected | `fringe.json` | no |
| 2 | cut, but only just: the bench | `bench.json` | its own appendix, to promote from |
| 3–5 | in the cube | `pool.json` | every section |

How a card earns its rating, the house rules function by function, is written
in Italian in [docs/ratings](docs/ratings/README.md);
[In breve](docs/ratings/In-breve.md) is the one-page version.

## Statuses

A card can carry at most one status:

| Status | Meaning |
|---|---|
| **Banned** | On the Banned list: kept out of the cube whatever its rating. |
| **Reference** | Not a card you play. It is a helper card printed to track an effect during the game, such as The Ring Tempts You, The Undercity or the Monarch. |
| **Jolly** | A wildcard. Everyone who chipped in for the cube picks one card to add, whatever its rating, and it is printed and goes in the box. |
| **Heirloom** | Kept for its historical or sentimental value. The rating stays on merit, and the card is printed and goes in the box whatever that rating is. |

A card with a status is set apart from the pool. At any rating it is left out of
the cube analysis, and `make-list` writes it in a section of its own.

## Card entries

Entries are keyed by Scryfall's `oracle_id`, so a card is one entry however many
times it has been printed.

```json
"646f9ad8-9d18-4b42-954a-e21a62e9f0e8": {
  "name": "Aang's Iceberg",
  "rating": 4,
  "scryfallId": "6cd25a10-…",
  "effects": ["Filter"],
  "reviewedAt": "2026-09-10T15:29:…"
}
```

| Field | Meaning |
|---|---|
| `name` | Card name, for reading only; the key is what identifies the card. |
| `rating` | 0–5, see above. It also decides which file the entry is in. |
| `status` | `Banned`, `Reference`, `Jolly` or `Heirloom`; omitted for a normal card. |
| `scryfallId` | The exact printing (the art) the card is kept in. |
| `effects` | Effect tags from the ontology below, in the order of the table. |
| `reviewedAt` | When a person confirmed the entry in the tagger. Without it, the tags are only the classifier's proposal. |

## Effect ontology

Every card carries zero or more of the 33 tags below. They describe what the
card does **for the cube**: what it answers, what it gains, what it enables.
General rules:

- **A card can carry several tags.** An entering creature that also exiles a
  permanent is both what it makes and what it answers.
- **Tags describe what a card does to or for something else.** A creature that
  pumps, shields or mills only itself has a stat line, not an effect.
- **A tag has to be what the card is for.** A small rider on a card that does
  something else does not earn a tag of its own.
- **Card types are not effects.** Creature and Land are the card's type, which
  the tagger filters on.
- **The classifier proposes and a person decides.** `classify` reads each
  card's rules text and fills in `effects`, but only a review in the tagger
  stamps `reviewedAt` and makes the tags final.

| Effect | What it is, and what it is not |
|---|---|
| **Tokens** | CREATURE bodies on your side besides the card (Lingering Souls): tokens, for a turn too, earthbend, manifest, cloak, an animated land, other noncreature or token, a copy of a creature or creature SPELL. A noncreature card or a spell face needs one; a CREATURE three at once or a repeat. No Treasure, Clue or Food, nor a tribe's trigger. |
| **Removal** | ONE creature/planeswalker gone FOR GOOD, by target or one each (edict, punisher): destroy, exile, damage, fight, INTO a library, made a Treasure, ANY toughness malus. Not YOUR OWN, anything TRIBAL, an exile that comes back, a GRAVEYARD card, "-2/-0" (Pacify), "each creature" (Wipe), a token's 1-point ping, or what only hits its blocker. |
| **Counter** | Somebody else's spell or ability taken off the stack — countered, exiled, back to hand or into the library — by an answer you time: a target, or a moment (flash, entering, face up, an instant that ends the turn). Counterspell. Not a trigger that counters whatever is cast, nor a counter for the card itself. |
| **RemovePermanent** | Somebody else's permanent of ANY type, chosen by you, gone for good: "destroy/exile target (nonland) permanent", a colour, the O-ring family, shuffled away, made a Treasure. Vindicate. Not an edict (they choose), a list of types, your own, a blink, nor an exile its owner may play. |
| **Wipe** | Several of somebody else's creatures gone at once, taken by a rule and not target by target: all or each, damage or -X/-X to each, returned, shuffled away, two or more or half sacrificed, an edict every turn. Wrath of God. Not one creature type, what fights it or didn't attack, your own, lands or artifacts alone. |
| **Bounce** | A nonland permanent that can be somebody else's leaves the battlefield but stays its owner's, who plays it again: back in hand, on or near the top of the library, or exiled where they may play it. Unsummon. Not itself as a price, your own alone, lands, spells, cards in a graveyard, the bottom or a shuffle. |
| **Ramp** | Mana of yours beyond the land of the turn: one more land in play, a source adding mana or discounting other spells every turn, or a burst that is the card's point. Rampant Growth. Not a land tapping for one, mana costing mana, a land for a land, mana for others, one Treasure per trigger, or attack mana that doesn't stay the turn. |
| **Disenchant** | An artifact or enchantment that can be somebody else's, named as artifact, enchantment or Aura (no other subtype), gone for good: destroyed, exiled, shuffled or sacrificed to an edict, one or all. Disenchant. An Aura on a creature or land counts. Not an artifact CREATURE (Removal) or a sweeper taking creatures too (Wipe). |
| **Discard** | An opponent loses cards from HAND by your card (Hymn to Tourach): discarded, exiled, put back on their library, or a whole hand shuffled away when you choose (Timetwister, Wheel). Not your own discard (a cost), a choice every player makes ("each player MAY", "any number"), or a hand reset every turn by itself. |
| **CardAdvantage** | Net count over zero (Ancestral Recall: -1 +3). The card itself and each card paid from HAND cost one; each card drawn, put in hand or played from a library, exile or graveyard gains one; a repeatable ability pays once. A permanent or graveyard card paid is free; only YOUR part counts. Net 0 is Filter if chosen; a sometimes gain is both. |
| **Filter** | YOU choose which cards you will have, not more: see more than you keep (one at most) or hand back as many as you take (Brainstorm). Only as the card's JOB: a spell or mode, an ability that comes AGAIN or costs the card, a land. Not a scry or loot made ONCE, a LAND kept, an OPPONENT's top. A gain only SOMETIMES is CardAdvantage too. |
| **Reanimate** | A nonland PERMANENT back from the dead onto the battlefield under YOUR control, its cost skipped (Reanimate): out of a graveyard, out of the exile this card put it in from there, or as a token copy; any mana value. Not a card bringing ITSELF back, nor one for a creature TYPE only. A land: Ramp only if this card filled the graveyard. |
| **Buff** | Raises POWER/TOUGHNESS for something else, when that is what the card is FOR: permanent, over an area, or bigger than +1/+1. A lone +1/+1 counts only on a pump spell or an engine; on a creature, only as counters or Roles. Not a bite (Removal), a self-pump, a pump only a tribe (colorless too) or tokens get, or a keyword but double strike. |
| **Protection** | Keeps another PERMANENT alive, chosen in response or over an unconditional AREA of yours: keyword shield, prevention, redirection, regeneration, return from death, saving blink or unsummon, shield counter, phasing. Not chosen at sorcery speed, a tribe's, a fog, its own, a spell's, nor damage a creature DEALS (Pacify). |
| **Burn** | An OPPONENT loses life to what the card does (Lightning Bolt): damage reaching a face, life lost or paid to stop the card, from two or one again and again; a hasty body gone at end step. Damage at a creature is Removal, "any target" both. Not your own life, a kill's charge or excess, a token's ability, nor life buying cards or a target. |
| **Sacrifice** | An outlet you can feed your OWN creatures or artifacts AGAIN AND AGAIN — a cost, a repeating trigger, every upkeep, or a card you recast. Destroying or exiling your own counts. Not once: entering, as you cast it, kicker, exploit. Not a price for damage or lost life, not an edict, not a land, not an artifact token. |
| **Steal** | Takes control of a PERMANENT somebody else controls, for a turn (Ray of Command) or for good (Control Magic), an EXCHANGE included, and the PLAYER for a turn (Mindslaver). A card of theirs played is CardAdvantage at most; their graveyard is Reanimate, Bribery Cheat, a life swap Burn. Not what you own, nor giving one AWAY. |
| **Tutor** | A card the searcher CHOOSES from their whole library or the sideboard, by type, NAME or just "a card", taken anywhere (Demonic Tutor). A land that may be NONBASIC counts ("a land card"); not a basic land, a land type or a land exiled (Ramp, ManaFixing, Filter), not learn's Lesson, not what turns up at random, not the top N. |
| **ManaFixing** | The colour you lack, not more mana: a land of several colours or fetching a land, a land to HAND (also beside one put in play) or landcycling, mana PAID that comes back another colour, a Treasure of yours, a basic type added to lands. Evolving Wilds. Any colour for a tap, a life, a sacrifice or a trigger is Ramp (Birds), unless a land. |
| **Pacify** | Somebody else's creature stops mattering without leaving for good. Pacifism. A LOCK that lasts (Aura, stun, no untap, small body, phasing, attack tax) or a STOP at instant speed (tap, -5/-0, -4/-0 to all theirs, base 0-2, flicker, out of combat). Not your own, a stop at sorcery speed or on its own attack, a tax paid once, a Fog. |
| **LandDestruction** | A land that may be somebody else's leaves the battlefield for your card (Stone Rain): targeted as a land (type list, basic type, nonbasic), a land edict, any sweep that takes them (Balance, Apocalypse), or the Aura on it that destroys it. Not your own, not one in a GRAVEYARD, not "target permanent", not mana denial. |
| **Mill** | ANOTHER player loses cards off the top or bottom of their library to your card (Glimpse the Unthinkable): into their graveyard, blind or chosen by you, or exiled (three or more to play; searched out, Denying Wind); three cards or more once, any number again and again. Not your own library, a reveal they keep part of, or a token's. |
| **Regrowth** | A card of YOUR graveyard comes back as a card to play: into the HAND (lands too), onto the TOP of the library, or CAST from there or from the exile it was moved to, a copy too. Not the card ITSELF (flashback, unearth), a creature TYPE only, the BOTTOM of a library, an opponent's graveyard alone. Straight to the battlefield is Reanimate. |
| **Redirect** | A spell or ability ALREADY ON THE STACK, anybody's, made over without countering it: new targets, a new controller, or a copy — aimed, the next one, or each one you cast (Redirect, Fork). Not a card copying itself, a copied creature spell (Tokens), an ability copied on every use, demonstrate, or a copy only on itself or yours. |
| **Cheat** | Skips the mana cost of a card YOU CHOSE: a NONLAND permanent from hand (Sneak Attack) or SEARCHED from any library (Natural Order, Bribery), or a standing free cast or fixed alternative cost (Omniscience). Nothing off the TOP of a library, under any cap, tribal, or sent back to hand. A graveyard is Reanimate, a land Ramp. |
| **Fog** | The attack on YOU made harmless (Fog): combat damage prevented for the turn, damage to you prevented, once or again and again (Circle of Protection), combat skipped or forbidden, turn ended, you with protection. Your creatures saved too: Protection as well. Not one creature stopped or an attack tax (Pacify). |
| **GraveyardHate** | A graveyard that can be another player's made useless (Tormod's Crypt): cards exiled from it or put back in the library, one at a time too; exiled before they get there, always (Leyline of the Void); cards there that can't be used. Not your own graveyard, a card cast or reanimated from theirs, or one creature's death. |
| **Tax** | A rule that stays and makes what the others do cost more or forbids it (Thalia, Rule of Law): spells, abilities switched off, untapping rationed, permanents entering tapped, searching or extra cards. Not for one turn (Silence), an attack tax or one permanent (Pacify), nor a cost to target yours (Protection). |
| **LifeGain** | You gain life again and again, even 1 (Soul Warden), or four or more at once, or an amount that grows. Lifelink printed or given for good. Not one to three life once, lifelink for a turn or a small token's, Food, or life an opponent gains (Swords to Plowshares). |
| **LifeGainAffinity** | Pays you for gaining life (Ajani's Pridemate, Archangel of Thune): each time you gain it, if you gained some this turn, as much as you gained, more life gained than written, or a life total of 25 or more. Gaining life alone is LifeGain. Not what the opponents gain, nor an amount equal to your life total. |
| **DeathAffinity** | Pays you when other permanents die or are sacrificed, whoever they belong to (Blood Artist, Mayhem Devil), or for what died this turn (morbid). Making somebody sacrifice is Sacrifice. Not what only leaves the battlefield, the sacrifice of one type (a Clue, a Treasure), a tribe's death, the card's own, or one it killed or enchants. |
| **ExtraTurn** | One more turn (Time Walk) or one more combat phase (Relentless Assault), also if you lose the game later. Not a turn given to an opponent, an extra upkeep or end step, or a creature that only untaps. |
| **Clone** | A copy of another permanent or card on the battlefield: it enters or becomes a copy, also for a turn (Clone, Mirrorweave), or a token copies another card (Rite of Replication; Tokens too). Not a token copy of the card itself or of a token (Esika's Chariot, populate): Tokens alone. Not a copy of a spell (Twincast). |
| **Draft** | Works during the draft or on what happened in it: an extra pick (Cogwork Librarian), something noted or chosen as you drafted it (Garbage Fire), a card you drafted and left out of the deck (Arcane Savant). Every Conspiracy too (Backup Plan). Its other tags stay. |

These are the tagger's tooltips, word for word. The full rulings — each
boundary with the date it was decided — are in
[`docs/ontology`](https://github.com/Calafan/ScatoloneDownloader/tree/main/docs/ontology),
one file per tag, with the tooltips in
[`EffectGlossary.cs`](https://github.com/Calafan/ScatoloneDownloader/blob/main/ScatoloneDownloader/Mtg/EffectGlossary.cs).
When this table and the code disagree, the code is right.

## Working on the cube

All commands belong to
[ScatoloneDownloader](https://github.com/Calafan/ScatoloneDownloader) and take
`-m <metadata dir>`.

| Command | What it does |
|---|---|
| `sync` | Downloads the cards missing from `Source/` and adds them as unrated entries with proposed effects. It never changes the rating, status or effects of an entry already here. |
| `tag` | Opens the web tagger: rating, status and effects, one card at a time, saved on every keystroke. It opens on the review queue. |
| `classify` | Proposes effect tags from each card's rules text. It never touches a reviewed entry. |
| `audit` | Lists reviewed cards that say the same thing but were tagged differently. |
| `report` | Writes the cube statistics, `Cubo_Analysis.md` and `Cubo_Analysis.html`. |
| `make-list` | Writes the pool as a download list, statuses in their own sections. |
| `restore` | Downloads again every image missing from `Source/`. |

## Banned mechanics

Cards with these mechanics are kept out of the cube altogether. They are not in
the Banned list either, so they need a fresh look if a mechanic is ever brought
back:

- The Ring tempts you
- Start your engines!
- The Initiative
- Conjure (a card created out of nothing, from the digital-only sets)

---

Card data and images come from [Scryfall](https://scryfall.com). *Magic: The
Gathering* is a trademark of Wizards of the Coast; this is an unofficial fan
project.
