# Solo Academy Research Note — Movement, Hazard Pressure, and Deck Validation (30 December 2026)

## Purpose

This note consolidates a rules-checked method for evaluating the Hero Resource deck, its complementary Hazard deck, free movement, route choices, and repeatable practice scenarios. It is a research draft, not a replacement for the card-by-card deck lists. Where the exact current card inventory is not present in the repository material inspected for this note, no card identity or count is invented.

## 1. Rules baseline: keep three quantities separate

The official consolidated rules distinguish the normal Hazard draw, the solo variant's number of Hazard cards drawn, and the company's Hazard Limit.

### Normal Hazard draw

When a Wizard company moves to a non-Haven, the normal Hazard draw is the darker number on the destination site card. When it moves to one of its Havens, the draw is based on the site of origin. The special Fallen-wizard and Balrog rules differ, but they are outside this Hero/Wizard guide.

### Solo Hazard draw

The published community solo procedure used as the Academy's chosen teaching variant says to draw:

**2 + (2 × the normal Hazard draw)**

Thus normal draws of 1, 2, 3, and 4 become solo draws of 4, 6, 8, and 10 respectively. This is a solo-scenario procedure, not a change to the official multiplayer rules. Keep the source and variant label visible in the guide.

### Hazard Limit

The official base Hazard Limit is the current company size or 2, whichever is greater. It is fixed for that company's Movement/Hazard Phase, even if characters are eliminated during that phase. For a five-character company, the base limit is 5. It is not derived from the number of cards drawn, nor is it recalculated after combat.

**Table reminder:** draw enough cards to create the solo Hazard hand; play no more cards than the company's Hazard Limit; and only play cards whose normal rules conditions are satisfied.

## 2. Free movement: choose the movement method before evaluating the route

### Starter Movement

Starter Movement is legal when one of the following applies:

- The company starts at a Haven listed as the destination site's nearest Haven.
- The destination is a Haven listed as the current site's nearest Haven.
- Both sites are Havens and each site's card lists a site path to the other.

The Starter Movement site path uses the printed region sequence. It includes the region types shown there and the names of the origin and destination regions, but not the names of intervening regions.

### Region Movement

Region Movement must connect the origin and destination through no more than four consecutive regions (unless a specific effect increases that maximum), with no repeated regions. Both the origin region and destination region count toward the four. The player declares the actual sequence when the destination is revealed; the route must already have been legal when movement was declared during the Organization Phase.

The Region Movement site path includes the types and names of every region in the declared sequence. It can therefore expose more named-region creature keys than Starter Movement.

### Creature-keying checklist

For each creature, check the key printed on the card against:

1. A region type in the company's site path, counting repeated symbols as required (the matching regions need not be consecutive); or
2. A region name in the company's site path, where the creature text permits that named key; or
3. The destination site's type or name, where the creature permits a site key.

Do not treat a map adjacency as sufficient proof of a legal creature key. Do not treat an intermediate region name as present in a Starter Movement site path merely because the route crosses that region geographically.

## 3. Route planning worksheet

Complete this before drawing the solo Hazard hand.

| Field | Record |
|---|---|
| Origin and destination | Exact site cards |
| Movement method | Starter / Region / other rule |
| Legal movement proof | Nearest-Haven test or ordered region sequence |
| Region count | Count both endpoint regions for Region Movement |
| Repeated region check | Pass / fail |
| Site path types | List every region type |
| Site path names | Only names actually included by the chosen method |
| Destination site type/name | For site-keyed creatures |
| Normal Hazard draw | Dark number on destination, or origin when returning to Haven |
| Solo Hazard draw | 2 + twice the normal draw |
| Base Hazard Limit | Company size or 2, whichever is greater |
| Legal creatures in current Hazard hand | Card-by-card, with the exact key stated |
| Legal non-creature Hazards | Card-by-card, with target/condition stated |

### Route comparison example: Rivendell to Bag End

The official rules' worked site-path example identifies the region-type sequence as Wilderness → Wilderness → Free-domain. Under Starter Movement, the named regions are Rhudaur (origin) and The Shire (destination). Under Region Movement, the intervening region Arthedain is also named if the declared route includes it.

This produces a useful teaching comparison:

- A creature keyed to a matching region type may be playable under either method, subject to the printed symbols and count.
- A creature keyed specifically to Arthedain may be playable on the Region Movement path but not on the Starter Movement path.
- A creature keyed to a site type/name must be checked against Bag End itself, not against a region in the path.

This is a rules illustration, not a claim that the route is the best strategic choice in every game. Compare the destination's normal Hazard draw, the solo multiplier, and the actual hand before deciding.

## 4. Complementary Hazard deck audit

A Hazard deck is not judged by creature count alone. Test each card against the Hero deck's actual plan and the Location deck's actual route network.

Create one row per physical Hazard card with these columns:

- Exact card name and manifestation.
- Creature / event / other hazard category.
- Printed region-type keys.
- Printed named-region keys and any special text.
- Printed site-type keys and any special text.
- Legal on the planned route(s)? Name the exact route and key.
- Legal against the stationary company at its current site?
- Target or active-condition requirements for non-creature Hazards.
- Expected usefulness: frequent / occasional / rare / currently unsupported.
- Decision: retain / test / replace only after evidence.

Do not label a card “dead” merely because it is not playable on one route. Evaluate it across the full intended Location deck and against a company that sometimes remains at a site. Conversely, do not count a creature as route coverage unless a specific key actually matches.

### Testing principle

The solo Hazard deck is recycled repeatedly. The independent solo guide notes that the defeated-creature treatment depends on the scenario: in a scoring scenario, creatures that award kill MPs leave the Hazard cycle; in a non-scoring teaching scenario, the scenario may instead return non-unique defeated creatures to the cycle. State which scenario rule is being used before comparing deck pressure.

The independent guide also recommends tailoring the Hazard deck to the Resource and Location decks and describes an approximately even creature/general-hazard split as a useful starting point, not a universal rule. Retain the existing 30-card baseline only as a provisional teaching list until its exact inventory and route coverage have been checked.

## 5. Hero Resource deck audit

For each Resource, record:

- Exact card name and type.
- Required site type, site name, region, character, item, or other condition.
- Whether the current Location deck contains a legal destination.
- Whether the starting company can satisfy the play condition.
- Whether the card is useful in the opening, mid-game, or late game.
- Whether it supports the declared objective or scoring plan.
- Whether another card is required first.
- Whether the card is unique and whether duplicate-draw risk exists.
- Decision: core / useful support / route-dependent / replace after testing.

An opening-hand review must not assume the deck can access a Resource simply because the card is present. Check whether the company can reach a legal site, survive the route, enter the site, and satisfy the card's play conditions.

## 6. Practice scenarios

### Scenario A — calculate before you draw

A Wizard company of five characters moves to a non-Haven whose printed normal Hazard draw is 3.

1. Normal Hazard draw: 3.
2. Solo Hazard hand: 2 + (2 × 3) = 8.
3. Base Hazard Limit: max(5, 2) = 5.
4. The hazard player may draw eight cards under the selected solo procedure, but may play no more than five hazard actions that count against the limit.
5. If a character is eliminated during the phase, the already-set base limit remains five.

### Scenario B — return to a Haven

A Wizard company leaves a non-Haven whose normal Hazard draw is 2 and moves to its Haven.

1. Use the origin site's normal Hazard draw: 2.
2. Solo Hazard hand: 2 + (2 × 2) = 6.
3. Do not substitute the Haven's printed Hazard draw.
4. Separately calculate the company's Hazard Limit from its size at the start of the phase.

### Scenario C — region-name key

The company travels Rivendell to Bag End using the rules' illustrated route.

- Starter Movement: Rhudaur and The Shire are named; Arthedain is not named in the site path.
- Region Movement: if Arthedain is included in the declared legal sequence, it is named and may satisfy a creature's Arthedain key.
- In both cases, test region-type keys against the path and site keys against Bag End.

### Scenario D — a tempting but illegal creature

A creature has a double-Wilderness key. The declared site path contains only one Wilderness region and the destination site is a Ruins & Lairs.

The creature cannot be keyed to double Wilderness because the path does not contain two Wilderness regions. It may still be playable if its card also independently permits a Ruins & Lairs site key and the destination matches. Never infer a second legal key from the first.

### Scenario E — choose the safer route

Compare Starter Movement and Region Movement only after establishing that both are legal. Record:
- exact region types in each site path;
- exact region names exposed by each method;
- destination site type;
- normal Hazard draw and solo draw;
- every creature in the sampled Hazard hand that can legally key to each route.

Then compare the routes on actual playable threats, not on a vague “safe/unsafe” label.

## 7. Source hierarchy and scope

1. **Rules authority:** Council of Elrond consolidated Official Game Rules, updated 7 February 2026. Relevant sections: 1.5 (deck construction), 2.II.7 (movement declaration and methods), 2.IV.ii (site paths), 2.IV.iii (Hazard Limit), 2.IV.v (normal draws), and 2.IV.vii (playing Hazards and creature keys).
2. **Solo variant reference:** “My Solo Rules” on Solo Scenarios for Middle-Earth CCG. Its five-card hand and Hazard draw multiplier are scenario rules, not the normal multiplayer rules.
3. **Deck-building context:** “Getting Started” on Solo Scenarios for Middle-Earth CCG recommends beginning with Hero/Wizard decks and explains that random starter contents may produce card dependencies or imbalance.

This note deliberately does not certify the exact 36-card Hero list or 30-card Hazard list: those require the actual card-by-card inventory to be inspected and reconciled. It also does not change the user's physical card lists or recommend proxy cards.
