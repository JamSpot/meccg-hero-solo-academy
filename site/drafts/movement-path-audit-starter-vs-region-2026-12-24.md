---
layout: page
title: Movement Path Audit — Starter vs Region Movement
---

# Movement Path Audit: Starter Movement, Region Movement and creature keying

**Prepared:** 24 December 2026  
**Status:** substantial rules-audit draft for review  
**Scope:** conventional Hero/Wizard solo play using the Academy's locked physical-card baseline.

## Why this audit matters

The Free Movement Field Guide correctly separates Starter Movement from Region Movement, but the rules comparison needs one more layer of precision before route examples are treated as authoritative:

- **Starter Movement** and **Region Movement** create different company site paths.
- A Region Movement path includes the **names and types of every region** declared.
- A Starter Movement path includes region types, plus the names of the origin and destination regions; it does **not** name the intervening regions.
- Region Movement cannot repeat a region during the same movement.
- The four-region maximum includes both the origin and destination regions.

This affects which creature cards can legally be keyed to a moving company. It is not just a map-navigation detail.

## 1. Declare the movement method first

### Starter Movement

Starter Movement is legal when one of the following applies:

1. The company is at a Haven listed as the nearest Haven on its new non-Haven site card.
2. The new site is a Haven listed as the nearest Haven on the company's current non-Haven site card.
3. Both sites are Havens and each site card lists a site path to the other Haven.

For a Wizard/Hero company, also check any special restriction applying to the particular site or card effect.

**What the Hazard player sees:** the company's Starter Movement site path is determined from the relevant site card(s). It contains the listed region types and the names of the origin and destination regions, but not the names of any intervening regions.

### Region Movement

Region Movement is normally the flexible method for travelling between non-Haven sites without returning to a Haven.

To declare it legally:

1. Start with the region containing the current site.
2. Add adjacent regions in order.
3. Finish with the region containing the destination site.
4. Include both endpoint regions in the count.
5. Use no more than four regions.
6. Do not repeat any region in the same movement.
7. Check adjacency using the region cards' adjacency lists, not visual proximity alone.

If origin and destination are in the same region, the path is that one region. If they are separated by more than four regions, use an intermediate site and make another movement on a later turn, unless a specific effect changes the limit.

**What the Hazard player sees:** the company path is the complete declared sequence, including the names and types of all regions traversed. The company path may differ from the printed site path on the destination site card.

## 2. Do not confuse three different things

| Term | What it means | What it is used for |
|---|---|---|
| Printed site path | The path printed on a non-Haven site card, or the relevant path printed on a Haven card | Starter Movement and cards that specifically refer to a site's printed path |
| Company's site path | The path created by the movement method chosen for this journey | Creature keying and other effects that refer to the moving company's path |
| Region sequence | The actual ordered region cards used for Region Movement | Movement legality and the complete named/type path exposed during that movement |

A Hazard that keys to a **region type** checks the region types in the applicable company site path. A Hazard that keys to a **named region** checks the region names actually included in that path. Do not import the names of intermediate regions from a map into a Starter Movement path when the rules do not include them.

Some cards refer specifically to the **site's site path**, rather than the moving company's site path. Read the exact wording and apply the appropriate path; do not assume those terms are interchangeable.

## 3. Why this changes Hazard legality

Consider a creature with a named-region key.

- If the named region is the origin region or destination region, it may appear in a Starter Movement company path, subject to the card's exact key.
- If the named region is only an intermediate region on a Starter Movement route, its name is not included in that company path merely because the printed path passes through that region type.
- If the company uses Region Movement through that named region, the declared company path includes the intermediate region's name and type, so the named-region key can be checked against it.

For a creature keyed to a region **type**, the comparison is different: Starter Movement includes the relevant printed region types; Region Movement includes the types of every declared region.

This is why route comparisons must list both the movement method and the resulting company path before counting legal creatures.

## 4. Movement draw and solo Hazard hand are separate calculations

The normal Hazard draw comes from the darker draw number on the relevant site card:

- Moving to a non-Haven site: use the destination site's Hazard draw.
- Moving to a Haven: use the site-of-origin site's Hazard draw.

The Academy uses the original printed *The Wizards* solitaire procedure:

\[
\text{Solo Hazard hand}=2+(2\times\text{normal Hazard draw})
\]

| Normal Hazard draw | Solo Hazard hand |
|---:|---:|
| 1 | 4 |
| 2 | 6 |
| 3 | 8 |
| 4 | 10 |

The solo formula changes the number of Hazard cards drawn; it does **not** change the declared company path, create extra region names, or increase the Hazard Limit.

The Hazard Limit is a separate ceiling, determined at the beginning of that company's Movement/Hazard Phase. For the Academy's five-Dwarf starting company, the ordinary base limit is five. Recalculate for the actual company size and any applicable modifiers; do not recalculate opportunistically after a character is wounded or eliminated during the phase.

## 5. Route worksheet — required fields

Complete one row for every company movement. Do not write a creature count until the path is verified.

| Field | Record |
|---|---|
| Site of origin | |
| Destination site and alignment | |
| Movement method | Starter / Region |
| Starter Movement proof | Nearest-Haven relationship or Haven-to-Haven relationship |
| Region Movement sequence | Ordered region names, including origin and destination |
| Region count | Must be 1–4; no repeats |
| Adjacency proof | Check each consecutive pair against the region cards |
| Company site path | Region names and types actually exposed |
| Printed destination site path | Record separately if relevant |
| Normal Hazard draw | Use destination, or origin if moving to a Haven |
| Solo Hazard hand | 2 + twice normal Hazard draw |
| Hazard Limit | Company size at phase start, minimum two, plus/minus applicable effects |
| Legal creature cards in hand | List each legal card and its specific key |
| Legal non-creature Hazards | List targets and conditions separately |
| Destination automatic attack | Record from the correct Hero site card |
| Site-phase objective | Resource/faction/ally/item and required skill |
| Recovery / fallback | Continue, stay, retreat next turn, or Haven recovery |

## 6. Apply the audit to the Academy's route studies

### Rivendell → Moria

The route workbook must state whether the company is using Starter Movement or Region Movement.

- For Starter Movement, verify Moria's printed nearest-Haven relationship to Rivendell and use the applicable printed site path.
- For Region Movement, write the actual sequence from the region containing Rivendell to the region containing Moria, with no repeated regions and no more than four regions.
- Do not assume that the two methods expose the same named-region keys.
- Confirm Moria's darker Hazard draw number from the physical Hero site card before applying the solo multiplier.
- Record Moria's automatic attack separately from Hazards played during the Movement/Hazard Phase; the site automatic attack is faced in the Site Phase if the company chooses to enter.

### Moria → Goblin-gate → Blue Mountain Dwarf-hold

Keep this as a two-leg non-Haven route study. For each leg:

1. Declare Region Movement or another legal method.
2. Record the exact ordered regions.
3. Confirm no region repeats and the total is at most four.
4. Check the adjacency lists.
5. Rebuild the creature-key list from that declared path.
6. Calculate the Hazard hand from the destination's normal draw.
7. Record the destination automatic attack and the decision whether to enter.

Do not reuse a creature-key count from a different movement method without checking the path again.

### Moria → Rivendell → Blue Mountain Dwarf-hold

The Haven leg uses the **site of origin** to determine the normal Hazard draw. The second leg must be assessed separately from Rivendell to Blue Mountain, using the correct Starter or Region Movement rules. The Haven stop may provide recovery, but healing changes wounded characters to tapped; it does not automatically untap them.

The route is not safer merely because it includes a Haven. Compare the actual solo Hazard hands, legal Hazard cards, automatic attacks, arrival condition, lost turn and recovery benefit.

## 7. Practice scenarios

### Exercise A — four regions exactly

A company begins in Region A and declares A → B → C → D, with D containing its destination site. All three adjacent pairs are confirmed on the region cards.

**Answer:** Legal on the four-region limit, assuming the company does not repeat a region and no special restriction applies.

### Exercise B — five regions

A company declares A → B → C → D → E, with E containing the destination.

**Answer:** Illegal for ordinary Region Movement. The company must choose a legal shorter route, use an intermediate site and move again on a later turn, or use a specific effect that permits the longer movement.

### Exercise C — repeated region

A company declares A → B → C → B → D.

**Answer:** Illegal. Region Movement may not pass through a given region twice during the same movement, even though the sequence has only five entries and the player may have found a way back to B.

### Exercise D — named region on Starter Movement

A creature can be keyed to a named region that lies between the origin and destination on a Starter Movement route, but that intermediate region's name is not part of the Starter Movement company site path.

**Answer:** The named-region key is not satisfied merely because the map shows that intermediate region. Check the actual Starter Movement company path and the creature's complete text.

### Exercise E — named region on Region Movement

The same company uses Region Movement and explicitly declares that named region as one of its intermediate regions.

**Answer:** The named region is included in the Region Movement company path. The creature may be keyed to it if every other requirement on the creature card is met.

### Exercise F — draw to a Haven

A company moves from a non-Haven site to a Haven. The origin site has a normal Hazard draw of three.

**Answer:** The normal Hazard draw is based on the site of origin, so the solo Hazard hand is 2 + (2 × 3) = 8. Do not use the Haven's own draw number for this movement.

### Exercise G — path versus Hazard Limit

A six-character company has a solo Hazard hand of eight cards.

**Answer:** Eight cards are drawn, but the ordinary base Hazard Limit is six. The Hazard player must choose legal plays within the limit, subject to card-specific exceptions and modifiers. The hand size is not the play limit.

## 8. Implications for the locked decks

### Hero deck

Keep the 36-card Hero play deck unchanged for the first three baseline games. The starting five-Dwarf company and the active Hero list remain as documented in the [Hero Deck Construction guide]({{ '/decks/hero-deck/' | relative_url }}).

The Hero deck's site objectives should determine the route plan. Do not add more site-playable Resources until the first three games show that the current targets are consistently stranded or inaccessible.

### Hazard deck

Keep the 30-card Hazard list unchanged for the first three baseline games. The current list is a teaching opponent, not a claim of optimal competitive balance.

The path audit does, however, require a more careful card-by-card legality check for creatures with named-region keys. Re-run the route-exposure matrix separately for Starter and Region Movement wherever both are legal. Do not treat the printed site path as the Region Movement path.

### Practice programme

For each of the first three games, record:
- the movement method selected for every leg;
- the exact company site path;
- every creature in the Hazard hand that was legal;
- every non-creature Hazard with a legal target;
- the number of cards drawn and number of Hazards actually played;
- company condition before and after the Site Phase;
- whether the chosen route advanced the mission.

This evidence will tell us whether a Hazard deck change is warranted. Until then, no card substitutions or purchases are recommended.

## 9. Sources and authority

- [Council of Elrond — Official Game Rules](https://councilofelrond.org/rules/): current consolidated movement rules, Starter and Region Movement, company site paths, Hazard timing, and draw procedure. The movement section specifies that Region Movement includes all named regions and types, with no repeats.
- [Council of Elrond Tournament Rules](https://meccg-rules.web.app/): concise overview of Starter Movement nearest-Haven requirements and the four-region limit.
- [The Wizards — original rules text](https://meccg.com/rules/by-expansion/the-wizards/): printed rules and the original solitaire procedure.
- [The Wizards rulebook — Solitaire Rules, page 66](https://www.vintageccg.com/wp-content/uploads/2023/01/Middle-Earth-The-Wizards-CCG-Rulesbook.pdf#page=66): five-card solo hand and the 2 + twice normal Hazard draw procedure.
- [My Solo Rules](https://meccg.wordpress.com/my-solo-rules/): independent solo variant and deck-building discussion; useful context, not the authority for the Academy's chosen procedure.

## Editorial disposition

This audit adds precision to the Free Movement Field Guide and the route-exposure work. It does **not** change the 36-card Hero deck, 30-card Hazard deck, 15-card Hero Location deck, or the Academy's selected original Wizards solitaire procedure.

Before any route example is promoted as a fully worked solution, its region sequence and adjacency must be checked against the physical region cards or an authoritative map, and its creature keys must be recalculated for the actual movement method.
