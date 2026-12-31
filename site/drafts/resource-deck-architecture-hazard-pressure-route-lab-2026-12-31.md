# Solo Academy Draft — Resource Deck Architecture, Hazard Pressure, and Route Lab
**Research date:** 31 December 2026  
**Status:** teaching draft; not a certified card-by-card deck list

## Why this draft exists

Recent notes sometimes described the 36-card Hero deck as if its exact card inventory had already been audited, and sometimes mixed standard constructed-deck rules with the three-deck solo format. This draft corrects that. The Academy must distinguish a *provisional custom solo build* from a complete, rules-certified tournament deck. It must also distinguish rules authority from the solo variant being used.

The aim here is practical: establish a dependable deck architecture, a route-selection method, and repeatable exercises without inventing card identities or recommending purchases before the physical inventory is verified.

## 1. The three-deck solo architecture

The solo method described in “My Solo Rules” uses:
- a Resource Deck, which drives the Hero player's game and contains playable resources and characters;
- a separate Hazard Deck, from which cards are drawn only during the Movement/Hazard Phase;
- a Location Deck, containing the sites available to the scenario.

The same source uses a five-card hand and the solo Hazard draw formula below. These are solo-variant rules, not standard multiplayer hand-size or deck-construction rules.

### Current Academy baseline — provisional, not card-certified

| Component | Working count | What the count means |
|---|---:|---|
| Hero Resource Deck | 36 | Custom solo deck; includes characters and resources |
| Separate Hazard Deck | 30 | Custom solo hazard stack |
| Hero Location Deck | 15 | Scenario's available Hero sites |

These counts are retained as a working setup only. They do not prove that every card in the current physical lists is legal, useful, or present in the user's collection. The exact card-by-card lists must be inspected before the Academy calls either deck definitive.

### Standard deck construction is a different format

The current Council of Elrond consolidated rules describe a standard play deck as 30–50 Resources, an equal number of Hazards, up to 10 non-avatar characters, and up to three Wizards (with no more than one of each unique card). The Hazard portion must include at least 12 creatures, subject to listed half-creature exceptions. A Wizard location deck uses Hero site cards. Standard starting hand size is eight.

Do not apply those construction counts mechanically to the separate Resource/Hazard/Location solo architecture. Explain the distinction every time a deck list is presented.

## 2. Solo draw, standard draw, and Hazard Limit

Keep these as three separate calculations.

### Normal Hazard draw

Under the standard Wizard rules, when a company moves to a non-Haven, use the darker Hazard number on the destination site card. When moving to a Haven, use the site of origin. This Haven-return exception is important: the Haven's own printed number is not substituted.

### Solo Hazard hand

The selected solo procedure says:

**Solo Hazard draw = 2 + (2 × normal Hazard draw)**

Examples:

| Normal Hazard draw | Solo Hazard cards drawn |
|---:|---:|
| 1 | 4 |
| 2 | 6 |
| 3 | 8 |
| 4 | 10 |

The drawn hand is not the number of hazards that can be played. Unplayed cards are discarded at the end of the Movement/Hazard Phase; when the Hazard Deck is exhausted, shuffle its discard pile to form a new Hazard Deck, following the selected solo rules.

### Base Hazard Limit

Under the consolidated standard rules, the company's base Hazard Limit is its current company size or two, whichever is greater. It is fixed for that company's Movement/Hazard Phase, even if a character is eliminated during the phase. The standard rule also includes a reduction if the hazard player accessed their sideboard during the preceding Untap Phase; this basic Academy scenario does not use that sideboard option unless an exercise explicitly says otherwise.

For a five-character company, with no sideboard reduction or other modifier, the base Hazard Limit is five.

## 3. Movement decision procedure

Choose and prove the movement method before assessing creature keys.

### Starter Movement

Starter Movement is legal when:
1. the current site is a Haven listed as the nearest Haven on the destination site's card; or
2. the destination is a Haven listed as the nearest Haven on the current site's card; or
3. both sites are Havens and each site's card lists a site path to the other.

The site path for Starter Movement is prescribed by the Haven card(s) or the non-Haven destination card. It contains the listed region types and the names of the origin and destination regions, but not names of intervening regions.

### Region Movement

Region Movement must connect the origin and destination through no more than four consecutive regions (unless an effect increases the maximum), without repeating a region. Both endpoint regions count toward the four. The player declares the actual region sequence when the new site is revealed, and that route must have been legal when movement was declared in the Organization Phase.

The Region Movement site path contains the types and names of every region in the declared sequence.

### Creature key checklist

For each creature in the drawn Hazard hand, test each possible key independently:
- Region-type key: does the site path contain the required region type? If the creature shows the same region type more than once, the path must contain at least that many matching regions; they need not be consecutive.
- Named-region key: is that exact region name included in the site path under the selected movement method?
- Site-type or named-site key: does the company's new site match the printed site type or permitted site name? If the company did not move, its current site is the new site for this purpose.

A creature is not legal just because the route is geographically nearby. State the exact key when declaring it.

## 4. Worked route comparison: Rivendell to Bag End

The current consolidated rules give this site-path example:
**Wilderness → Wilderness → Free-domain.**

Under Starter Movement, the named regions are Rhudaur (Rivendell's region) and The Shire (Bag End's region). Arthedain is not named in the Starter Movement site path, even though it is an intervening region geographically.

Under Region Movement, if the declared legal sequence includes Arthedain, then Arthedain is named in the site path.

Therefore:
- a double-Wilderness creature can key to the path if both Wilderness regions are present; the two matching regions need not be consecutive;
- a creature keyed specifically to Arthedain may use that named-region key under the Region Movement route that includes Arthedain, but not under this Starter Movement site path;
- a creature keyed to Ruins & Lairs may still be playable if Bag End's site type matches, regardless of whether Arthedain is named.

This is a legality comparison, not a claim that one method is always safer overall. The solo Hazard draw depends on the destination's printed normal Hazard number (or the origin site's number when returning to a Haven); the Hazard Limit is calculated separately.

## 5. How to audit the complementary Hazard Deck

Do not judge a Hazard Deck by creature percentage alone. Audit every physical card against the intended Resource Deck, Location Deck, company, and scenario.

Use one row per card with:
1. exact card name and manifestation;
2. creature, event, or other Hazard type;
3. printed region-type keys;
4. named-region keys and relevant card text;
5. site-type and named-site keys;
6. target and active-condition requirements;
7. exact route(s) on which the card is legal;
8. whether it can affect a stationary company at its current site;
9. expected frequency: frequent, occasional, rare, or unsupported;
10. decision: retain, playtest, or consider replacement only after evidence.

A card that misses one route is not automatically dead. Conversely, do not count it as coverage without an actual matching key and legal target.

The independent solo guide recommends tailoring the Hazard Deck to the Resource and Location Decks and describes an approximately 50/50 creature/general-Hazard balance as a useful starting point, not a universal requirement. It also warns that a powerful creature may cycle through the deck several times. The Academy's 16-creature/14-other split is therefore a provisional balance hypothesis, not proof of quality.

### Scenario mode must be recorded

The independent solo method distinguishes how defeated creatures are treated:
- In a scoring scenario, defeated creatures that award kill MPs are placed in the Marshalling Point Pile and leave the Hazard cycle.
- In a non-scoring teaching scenario, the scenario may specify that defeated non-unique creatures are discarded normally and can return when the Hazard Deck is reshuffled.

Do not compare test results from these two modes as if they were the same difficulty setting. Unique cards and any specific scenario instructions still need their normal treatment.

## 6. How to audit the Hero Resource Deck

The Resource Deck includes the cards that drive the objective and the characters that can be brought into play. For every card, record:
- exact card name, manifestation, and type;
- play condition and required site type/name;
- required character, item, faction, or other prerequisite;
- whether the Location Deck contains a legal site;
- whether the starting company can reach that site by a legal route;
- whether the company can realistically survive the route and site automatic-attack;
- whether the card is useful early, mid-game, or late;
- whether it advances the scenario's stated objective;
- whether it is unique or duplicates a role already covered.

An opening hand is not “good” just because it contains high-value Resources. A Resource is accessible only if the company can reach a legal site, survive the movement and site risks, enter the site, and meet the card's play conditions.

For the first expedition, separate:
- **objective cards** — the specific item/faction/ally or other objective the scenario is built around;
- **enablers** — cards that improve movement, survival, influence, or the ability to play the objective;
- **recovery and flexibility** — cards that help recover from a poor draw or failed attempt;
- **dead-draw risks** — cards whose conditions cannot be met on the selected route or with the available characters.

Do not replace a card until the audit identifies the actual problem and at least one owned or realistically obtainable legal alternative.

## 7. Practice lab

### Exercise A — calculate the solo draw

A five-character Wizard company moves to a non-Haven whose darker site-card number is 3.

- Normal Hazard draw: 3.
- Solo Hazard hand: 2 + (2 × 3) = 8.
- Base Hazard Limit: max(5, 2) = 5.
- Draw eight cards, but play no more than five actions that count against the Hazard Limit, and only if each is legal.

### Exercise B — Haven return

A Wizard company leaves a non-Haven with a darker number of 2 and moves to its Haven.

- Use the origin site's normal Hazard draw: 2.
- Solo Hazard hand: 6.
- Do not use the Haven's printed number.
- Calculate the Hazard Limit separately from the company size at the start of its Movement/Hazard Phase.

### Exercise C — named region

A company travels Rivendell to Bag End by the rules' illustrated site path.

- Starter Movement names Rhudaur and The Shire, not Arthedain.
- Region Movement names every region in the declared route, including Arthedain if that is the chosen legal sequence.
- A named-Arthedain creature key is therefore available only in the second case.
- A site-type key must be tested against Bag End itself.

### Exercise D — double region key

A creature has a double-Wilderness key. The declared site path contains only one Wilderness region, and the destination is a Ruins & Lairs.

- The double-Wilderness key is illegal because only one Wilderness region is present.
- The creature may still have a separate Ruins & Lairs site key if that key is printed on the card and Bag End or the actual destination is a Ruins & Lairs.
- Never use a failed region key as evidence for a separate site key; test each key independently.

### Exercise E — route choice under pressure

For two legal routes to the same objective site, record:
- movement method and exact site path;
- region types and names;
- destination site type;
- normal Hazard draw and solo draw;
- Hazard Limit;
- every creature in the sampled Hazard hand that can legally key to each route;
- every event Hazard whose target and condition are satisfied.

Choose the route by actual legal pressure and objective access, not by a generic “safe route” label.

### Exercise F — deck cycle

Run the same route three times in a non-scoring teaching scenario and then three times in a scoring scenario. Keep the shuffle and card-draw method consistent. Record:
- cards drawn per route;
- legal cards available;
- hazards actually played;
- defeated creatures removed or recycled;
- damage, wounds, corruption, and lost turns;
- whether the objective was reached.

Do not change the Hazard list between the paired tests. Change only the scenario's stated defeated-creature treatment.

## 8. Source hierarchy and editorial rules

1. **Rules authority:** Council of Elrond consolidated Official Game Rules, updated 7 February 2026. Relevant sections include 1.5 (standard deck construction), 1.10–1.11 (starting site and standard hand), 2.II.7 (movement legality), 2.IV.ii (site paths), 2.IV.iii (Hazard Limit), 2.IV.v (normal draw), and 2.IV.vii (Hazard play and creature keys).
2. **Solo method:** “My Solo Rules” on Solo Scenarios for Middle-Earth CCG. It specifies a five-card hand, the solo Hazard draw multiplier, three separate decks, and scenario-dependent treatment of defeated creatures.
3. **Beginner deck context:** “Getting Started” on Solo Scenarios for Middle-Earth CCG recommends beginning with Hero/Wizard decks and notes that random starter contents may create card dependencies or imbalance.

Editorial safeguards:
- Label solo-variant rules as solo-variant rules.
- Never present a provisional deck count as a verified inventory.
- Never invent card names, counts, or route Hazard numbers.
- Cite the exact official rule section for legality.
- Keep genuine physical cards as the only deck-building basis; no proxies.
- Keep Minion Arda material out of this Hero solo guide unless explicitly requested.

## 9. What remains unverified

The exact 36-card Hero Resource list, exact 30-card Hazard list, and exact 15-card Location list still require a physical card-by-card inventory audit. This draft does not claim those inventories are complete. Until the card list source is inspected, no specific card replacement or purchase recommendation is justified.
