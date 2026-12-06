---
layout: page
title: Free / Player-Directed Movement
---

# Free / Player-Directed Movement

**Terminology:** “free movement” is useful shorthand, but the rules term is **Region Movement**. It lets you choose a legal region route between sites, including routes to or from Havens; it does not mean movement is unrestricted or free of Hazard exposure.

The Academy uses “free movement” as a beginner-friendly phrase. The formal rules term is **Region Movement**. It gives you more choice than relying only on the printed Starter Movement network, but it is not unrestricted movement.

> **Need the table-side version?** Open the [Movement Decision Card]({{ '/reference/movement-decision-card/' | relative_url }}) for the short route legality, draw and Hazard Limit checklist. Return here for the detailed explanations and examples.

## The Captain's movement algorithm

**MISSION → DESTINATION → MOVEMENT TYPE → LEGALITY → SITE PATH → EXPOSURE → ARRIVAL → NEXT POSITION**

Start with this question:

> Where am I going, and what will that expedition achieve?

Do not start by moving a piece across a map and only afterwards deciding why.

## 1. Choose a destination

The destination is the site card the company intends to reach.

Example: **Rivendell → Moria**, because the mission is to acquire **Book of Mazarbul**.

The destination is selected during the Organization Phase. The movement must be legal for the movement type you intend to use.

## 2. Choose the movement type

For the Academy's Hero lessons, learn these in order:

- **Starter Movement:** uses the permitted nearest-Haven relationships and printed site-path information.
- **Region Movement:** lets you choose a legal sequence of adjacent regions.
- **Under-deeps Movement and Special Movement:** advanced lessons; their own rules and effects apply.

Starter Movement is not a universal route to every site. Check the actual site cards.

### Starter Movement or Region Movement?

| Question | Starter Movement | Region Movement |
|---|---|---|
| **When is it available?** | Only when the site-card / nearest-Haven conditions allow it. Check the actual site cards. | Normally between sites within four consecutive regions, including origin and destination, with no repeated region and legal adjacency. |
| **Who determines the path?** | The permitted path information comes from the relevant site card(s). | The resource player declares a legal sequence of regions for the site path during the Movement/Hazard Phase. |
| **Which names are exposed?** | The site path includes the origin and destination region names, but not the names of every intervening region. | The site path includes the names and types of all regions in the declared sequence. |
| **Why choose it?** | It can be a straightforward choice when the permitted printed path fits the mission. | It gives more route choice, but the named regions can also matter for Hazard keying. |

Neither option is universally safer. Starter Movement can reduce exposure to creatures keyed to a particular **intervening region name**, but its printed region types still matter. Region Movement can let you choose a useful legal route, but all named regions in that declared path are relevant to cards that key to those names. Check the actual Hazard cards rather than assuming one movement type is always best.

A useful beginner habit is to check Starter Movement first when moving to or from a Haven, then compare Region Movement if it is legal and offers a meaningful advantage. This is a decision aid, not permission to use Starter Movement when its site-card conditions are not met.

## 3. Check Region Movement legality

For normal Region Movement, the route must include the region containing the origin and the region containing the destination. It must follow legal adjacency, contain no repeated region, and use no more than **four consecutive regions**. Both endpoints count.

- **A → B → C → D:** four regions; potentially legal if all connections and endpoints are correct.
- **A → B → C → D → E:** five regions; too long for normal Region Movement.
- **A → B → C → B → D:** illegal because B repeats.

A map is a useful aid, but the region-card adjacency text is the authority when a map and card appear to disagree. Special card effects can change the normal limit; do not assume an exception unless the effect says so.

## 4. Planning the route and declaring the site path are related, but not identical

This timing distinction matters:

1. **During Organization:** choose the destination and declare movement. Check that the movement can be legal.
2. **During the Movement/Hazard Phase:** reveal the new site. If using Region Movement, declare the actual sequence of regions for the company's site path.
3. The chosen Region Movement route must be legal and the declared site path must match the regions actually used. The route must already have been capable of being legal when movement was initially declared during Organization; do not invent a new path after seeing the Hazard hand.

If the movement proves illegal when the new site is revealed, it is negated and the company remains at its origin, although it still conducts its Movement/Hazard Phase.

## 5. Movement route ≠ site path ≠ Hazard exposure

### Movement route

The legal sequence of regions the company uses to travel from its origin region to its destination region.

### Company's site path

The sequence used during the Movement/Hazard Phase to determine which creature Hazards can be keyed to the moving company.

- With **Starter Movement**, use the site-path information printed on the relevant site card. The printed path shows **region types**, not the names of all intervening regions; you do not choose a different route through named regions.
- With **Region Movement**, the region cards you declare determine the region types used for ordinary creature keying. Their names can also matter when a particular Hazard is specifically keyed to a named region.

### Hazard exposure

The practical result: which creature Hazards can legally be keyed to the site path or the new site, and what other legal Hazard effects can target the company.

For example, the teaching route **Rhudaur → Hollin → Redhorn Gate** from Rivendell to Moria passes through three Wilderness regions. That can satisfy a creature's double-Wilderness keying requirement if its own card text and all other conditions permit it. A creature keyed to a specific named region requires that region to be part of the declared Region Movement route and must meet the card's other requirements.

The site path does not direct movement by itself. It tells you which region types are exposed to creature keying, with named-region card text checked separately.

### A five-symbol Starter path can be legal

The Hero Iron Hill Dwarf-hold card lists Lórien as its nearest Haven. Lórien → Iron Hill is therefore a legal Starter Movement even though the printed site path contains five region symbols. The same five-region adjacency chain is **not** a legal direct Region Movement. This is not a contradiction: the four-region maximum belongs to Region Movement, not Starter Movement.

The difference can change Hazard legality. The direct Starter path has no Shadow-land or Dark-domain, so Seized by Terror is not legal. A staged Region Movement from Eagles’ Eyrie through Grey Mountain Narrows includes a Shadow-land and makes Seized by Terror legal against an eligible non-Wizard character. However, Hero Eagles’ Eyrie is not in the locked 15-site first-play Location deck, and its site card lists no playable Resource category. This is a supplementary map-only route exercise, not a baseline campaign route or a Resource stop. The staged route also adds a separate Movement/Hazard Phase and four extra solo Hazard draws.

Complete the [Site Path Tactics Lab]({{ '/scenarios/site-path-tactics-lab/' | relative_url }}) and its [model answer]({{ '/scenarios/site-path-tactics-lab/answer-key/' | relative_url }}) before using the Iron Hill route as a deck-building example.

### Read the symbols carefully: region type is not site type

MECCG uses different symbols for region types and site types. The case matters:

- Lowercase **{w}** is a Wilderness region; lowercase **{s}** is a Shadow-land region.
- Uppercase **{R}** is a Ruins & Lairs site; uppercase **{S}** is a Shadow-hold site.
- Uppercase **{D}** is a Dark-hold site.

**Moria is a Shadow-hold [{S}], not a Ruins & Lairs [{R}] site.** This matters when checking the Challenge Deck C Hazards. Lesser Spiders and Neeker-breekers can be played on the Rivendell–Moria teaching journey because the declared route contains Wilderness [{w}], not because Moria provides their Ruins & Lairs [{R}] site key. Watcher in the Water has its own explicit “may also be played at Moria” wording, so check that card's special permission separately.

## 6. A legal route is not automatically a good route

Before comparing maps, inspect the **Hero hand you actually drew**. The [Hero Opening Hand & Access Lab]({{ '/scenarios/hero-opening-hand-lab/' | relative_url }}) shows why a one-copy objective such as Book of Mazarbûl is not guaranteed in the five-card hand, and how the first two-card Moria draw changes access. A route to a site is only useful if the Resource is in hand (or a legal effect can find it), the site is in the Location deck, and the company can survive the trip. Do not choose a destination from the deck list as though every named Resource were already available.



When comparing two legal routes, ask:

- Which region types are exposed?
- Which named regions are exposed to cards keyed to a specific region?
- What creatures could now be legally keyed?
- What does the destination let me attempt?
- How damaged or tapped might the company be when it arrives?
- Where can the company go next?
- Does the next objective justify the risk?
- Is there a better recovery or consolidation plan?

The shortest route is not always best. A longer legal route might improve future position; a safer route might preserve the company for a more valuable expedition. Compare the whole expedition, not one movement in isolation.

In a full scoring game, also consider the **current composition of the Hazard deck**. Creatures defeated for kill MPs are removed from future Hazard cycles, so the same route can face a different mix later in the campaign. The [Hazard Deck Attrition Lab]({{ '/scenarios/hazard-deck-attrition-lab/' | relative_url }}) shows how the Moria draw changes as creatures leave the deck; the [Route Exposure Matrix]({{ '/scenarios/route-exposure-matrix/' | relative_url }}) shows which of the remaining cards are legal on each route.

### Why Region Movement removes the forced Haven detour

The original *The Wizards* rules explicitly explain that Region Movement gives companies more options: **a company need not move to a Haven every other turn**. That is the practical meaning behind the phrase “free movement” in this Academy. You can travel directly between non-Haven sites when the route is legal; a Haven is a recovery and planning choice, not a compulsory waypoint.

It is still a constrained movement system:

- Include the origin region and destination region.
- Use no more than four regions in the sequence.
- Check each adjacency on both Region cards; a map alone is not enough.
- Do not repeat a region in the same site path.
- Declare the actual Region Movement site path during the Movement/Hazard Phase after revealing the new site.
- Recheck creature keys against the actual path; a direct route can expose more named regions as well as region types.

The following three journeys form a connected teaching route from the opening Book mission to its storage destination. The solo draws use the Academy's selected procedure; the Hazard Limit is still calculated separately. The [Route Exposure Matrix]({{ '/scenarios/route-exposure-matrix/' | relative_url }}) audits the locked Hazard list against each declared path, so you can see which keys are genuinely satisfied rather than assuming a route is safe or dangerous from its name. The [Hazard Deck Balance Lab]({{ '/scenarios/hazard-deck-balance-lab/' | relative_url }}) then compares how the same route changes the number of cards drawn and which conditional cards have a target. It keeps route legality separate from whether a Hazard is likely to have a meaningful effect.

| Journey | Region sequence | Regions | Site-card numbers (opponent / you) | Hero draw | Academy solo Hazard draw | Five-Dwarf base Hazard Limit |
|---|---|---:|---:|---:|---:|---:|
| Rivendell → Moria | Rhudaur → Hollin → Redhorn Gate | 3 | 3/2 | Up to **2** | **8** | 5 |
| Moria → Goblin-gate | Redhorn Gate → Hollin → Rhudaur → High Pass | 4 | 2/1 | Up to **1** | **6** | 5 |
| Goblin-gate → Blue Mountain Dwarf-hold | High Pass → Rhudaur → Arthedain → Númeriador | 4 | 1/1 | Up to **1** | **4** | 5 |

**Read both numbers on the Hero site card:** the common notation is **opponent draws / you draw**. The first number is the normal Hazard-player draw used in the solo formula; the second is the Hero player's normal draw from the Hero play deck. A company with an avatar or a character of mind 3 or greater qualifies for the Hero draw and must draw at least one, up to the second number. Thus Moria is 3/2, the Hero version of Goblin-gate is 2/1, and Blue Mountain Dwarf-hold is 1/1 in the Hero location set. Do not substitute a Minion site card. The solo Hazard formula uses 3, 2 and 1 respectively. The Hazard Limit remains separate.

**Use Hero site cards throughout this guide.** In particular, the Hero *Blue Mountain Dwarf-hold* is a Free-hold in Númeriador with a 1/1 draw and no automatic attack. The separate Minion version has different site data and an automatic Dwarven attack; do not substitute it into the Hero Location deck.

All three routes are connected by the Region-card adjacency lists and use Wilderness regions. They are not automatically safe: the Hazard player must check every creature's printed region key, named-region key, site key, target and timing. The site automatic attack is a separate Site Phase encounter, not another Hazard Limit slot.

The Hazard Limit column assumes the five starting Dwarves are travelling together. If Gandalf joins that company, it contains six characters and its base Hazard Limit becomes 6. If Gandalf travels as a separate company, calculate a separate solo Hazard draw and a separate Hazard Limit for him.

**The important contrast:** Moria → Blue Mountain Dwarf-hold in one move would require Redhorn Gate → Hollin → Rhudaur → Arthedain → Númeriador: five regions. That is too long for normal Region Movement. From Moria, either use an intermediate site such as Rivendell or take another verified legal waypoint. Once at Goblin-gate, the four-region route to Blue Mountain is legal and avoids a Haven detour.

Sources: [The Wizards — Region Movement clarification](https://meccg.com/rules/by-expansion/the-wizards/) and [Council of Elrond Official Rules](https://councilofelrond.org/rules/). The printed Region cards remain the final adjacency check.

## 7. Route example — Rivendell to Moria

**Mission:** acquire Book of Mazarbul.  
**Origin region:** Rhudaur (Rivendell).  
**Destination region:** Redhorn Gate (Moria).  
**Teaching Region Movement route:** Rhudaur → Hollin → Redhorn Gate.

Before moving, check:

- three regions, including origin and destination;
- each adjacency against the region cards;
- no repeated region;
- the objective and likely site danger;
- the route's three Wilderness regions and resulting creature exposure.

During the Movement/Hazard Phase, reveal Moria and declare the Region Movement site path. The site path is used for Hazard keying; it does not itself move the company.

**Now forecast the Hazard exposure.** This path contains three Wilderness regions and explicitly names Redhorn Gate; the destination is Moria. In the Challenge Deck C teaching Hazard list, that can make several different creature cards potential candidates: Giant Spiders can use a double-Wilderness key, Cave Worm is keyed to Redhorn Gate, Wargs/Lesser Spiders/Neeker-breekers include Wilderness among their keys, and Watcher in the Water may be played at Moria. These are **potential legal plays**, not a promise that every card can be played at once: check each physical card, timing, target conditions and the remaining Hazard Limit. Important precision: Moria is a Shadow-hold [{S}], so Lesser Spiders and Neeker-breekers are candidates here via the route's Wilderness [{w}] regions, not via an {R} site key. The [Hazard Deck Construction guide]({{ '/decks/hazard-deck/' | relative_url }}) contains the full route-keying audit.


## A crucial comparison — why Rivendell to Moria uses Region Movement

Moria's site card lists **Lórien**, not Rivendell, as its nearest Haven. That means you cannot use Starter Movement to go directly from Rivendell to Moria.

You have two practical plans:

| Plan | Movement | What it means |
|---|---|---|
| **Direct teaching route** | Region Movement: **Rhudaur → Hollin → Redhorn Gate** | Three regions including both endpoints. Check each adjacency on the physical Region cards. The declared path names all three regions, so a Hazard keyed to an intervening named region may become legal. |
| **Starter Movement route** | Rivendell → Lórien, then on a later turn Lórien → Moria | Two movement phases. The first leg uses the Haven-to-Haven site path; the second is allowed because Moria lists Lórien as its nearest Haven. Check each printed site path. |

The direct Region Movement route is not automatically safer or more dangerous in every hand. It is more direct, but the declared region names can create additional named-region Hazard options. Starter Movement uses the printed site path's region types and the origin/destination region names; it does not expose the names of every intervening region. Compare the actual Hazard cards rather than assuming that fewer movement phases always means lower risk.

One useful precision check: **Cave Worm is keyed to Redhorn Gate, which is the destination region for Moria.** That named-region key is therefore available on either legal movement approach to Moria; it is not an example of a key that only Region Movement exposes. The direct Region Movement route additionally names Hollin, an intervening region. Do not claim that this creates a Cave Worm key—check the actual Hazard list for a card specifically keyed to Hollin.

For the second leg, Moria's printed automatic attack is **Orcs — four strikes with 7 prowess**. This is a site attack to resolve if the company enters; it is not part of the Hazard Limit. Check the physical Moria site card before play.

Sources: [The Wizards movement and site-path rules](https://meccg.com/rules/by-expansion/the-wizards/), [Moria site-card details](https://tolkiengateway.net/wiki/METW%3A_Moria), and the [Council of Elrond official rules](https://www.councilofelrond.org/rules/).

## 8. Route example — the Blue Mountain trap

Do not assume that because a destination is important, it is reachable in one movement. Moria is in Redhorn Gate, while Blue Mountain Dwarf-hold is in Númeriador. The direct sequence through Hollin, Rhudaur and Arthedain is five regions:

**Redhorn Gate → Hollin → Rhudaur → Arthedain → Númeriador**

That is too long for one normal Region Movement. Find a legal intermediate site and plan a second leg. Rivendell is one known teaching option: Moria → Rivendell can use Redhorn Gate → Hollin → Rhudaur, then Rivendell → Blue Mountain Dwarf-hold can use Rhudaur → Arthedain → Númeriador. This is an example, not a rule that every expedition must return to a Haven; use another intermediate site if its location and route have been verified.

## 9. Route example — Moria to Goblin-gate without returning to a Haven

This is a concrete example of travelling from one non-Haven site to another. It is an optional follow-up after the Book of Mazarbul expedition, not a required part of Game 1.

**Mission:** if the company is fit enough, travel to Goblin-gate to attempt the teaching deck's Gollum objective.  
**Origin:** Moria, in Redhorn Gate.  
**Destination:** Goblin-gate, in High Pass.  
**Proposed Region Movement route:** **Redhorn Gate → Hollin → Rhudaur → High Pass.**

Before declaring movement, check each adjacent pair on the physical region cards. This sequence contains four regions, includes both endpoints, has no repeated region, and is within the normal four-region limit if all adjacencies are confirmed. Neither endpoint is a Haven, so this trip does **not** require a Haven stop.

### Why this is not automatically the best route

- All four named regions are Wilderness, so the route creates substantial exposure to creatures whose printed keys match Wilderness or a required number of Wilderness regions.
- Because this is Region Movement, the names of all four regions are included in the declared site path. A named-region Hazard such as Cave Worm is therefore worth checking against the actual card text.
- Goblin-gate has its own automatic attack: **Orcs, three strikes with 6 prowess**. This is a site attack resolved when the company enters the site; it is not a free extra Hazard play.
- Gollum is listed for Goblin-gate in the historical Challenge Deck C player aid, but you still need to check the actual resource card, site rules and the company's condition before attempting it.

This route demonstrates the principle: **you can move between non-Haven sites when Region Movement is legal**. Returning to a Haven is a strategic option for healing or consolidation, not a mandatory step after every expedition. The trade-off is that a direct route may expose more region names and deliver the company to a dangerous site while already weakened.

Sources: [The Wizards rules — movement and site paths](https://meccg.com/rules/by-expansion/the-wizards/); [MECCG full spoiler list — Goblin-gate site entry](https://meccg.es/meta/cards/MeCCG%20Full%20Spoiler%20List.pdf); [Challenge Deck C player aid](https://meccg.es/meta/cards/list/MECCG-CD-playeraid_v1.0.pdf).

## 9A. Moria to Goblin-gate — a complete non-Haven forecast

After the Book of Mazarbul expedition, the company can consider Goblin-gate without first returning to a Haven.

**Region Movement route:** Redhorn Gate → Hollin → Rhudaur → High Pass. All four regions are Wilderness. The Region cards confirm each adjacency: Redhorn Gate connects to Hollin; Hollin connects to Rhudaur; Rhudaur connects to High Pass. The route includes both endpoints, repeats no region and uses the full four-region allowance. Check those same connections on your physical cards before declaring it.

For this move:

- Goblin-gate's normal Hazard draw number is **2**, so the Academy's solo procedure draws **2 + (2 × 2) = 6** Hazard cards.
- The Hero version of Goblin-gate is **2/1** (opponent / you), so the qualifying Dwarf company may draw up to **1 card** from the Hero play deck.
- A five-character company still has a base Hazard Limit of **5**.
- Goblin-gate's site automatic attack is **Orcs — three strikes with 6 prowess**. This is resolved at the site, not counted as a Hazard card.
- The four Wilderness regions can key the Wilderness creatures in the Challenge Deck C Hazard list. Cave Worm can also be keyed by the named Redhorn Gate region.
- **Seized by Terror is not legal on this route.** It requires a Shadow-land [{s}] or Dark-domain [{d}] region in the site path. Goblin-gate's site type is Shadow-hold [{S}], which is a different symbol and a different rule.

This is the difference between planning a route and simply choosing a destination: the route determines the creature keys, the destination determines its own site attack and normal Hazard draw, and the company condition determines whether entering is sensible.

### Use Goblin-gate as a waypoint without entering it

The Site Phase does not force you to explore every site. You may choose **not** to enter and explore Goblin-gate. If you do:

- the company does not face Goblin-gate's automatic attack;
- it may not take other actions or play cards during that Site Phase;
- it remains at Goblin-gate and may enter it on a later turn.

That means you can use Goblin-gate as a non-Haven waypoint instead of attempting Gollum. You still resolve the Movement/Hazard Phase and draw six solo Hazards on the way there. If you choose to enter Goblin-gate to play Gollum, you must face its three Orc strikes with 6 prowess first.

## 9B. Goblin-gate to Blue Mountain Dwarf-hold — finish the Book mission without a Haven

From Goblin-gate, the company can continue directly to Blue Mountain Dwarf-hold by Region Movement:

**High Pass → Rhudaur → Arthedain → Númeriador.**

The Region cards confirm each adjacency, and all four regions are Wilderness. This is a second legal four-region journey from one non-Haven site to another. Blue Mountain Dwarf-hold's nearest Haven is Grey Havens, but that matters to Starter Movement—not to this Region Movement route.

For the second leg:

- Blue Mountain Dwarf-hold's normal Hazard draw is **1**, so the Academy solo draw is **4**. The Hero draw is up to **1 card** from the Hero play deck.
- The five-character company's base Hazard Limit is **5**.
- Blue Mountain Dwarf-hold has **no automatic attack**.
- Wilderness-keyed creatures remain relevant; Cave Worm can also key to the named High Pass region.
- Seized by Terror remains illegal because the four regions contain no Shadow-land or Dark-domain.

The site is named **Blue Mountain Dwarf-hold**, but its printed site-type symbol is Free-hold [{F}]. Do not confuse a site-type symbol with the name of the site. Book of Mazarbul says it may be stored at a Dwarf-hold, and this is the Dwarf-hold in your Location deck.

During the Organization Phase while the company is at Blue Mountain Dwarf-hold, the Book's bearer may store it. The bearer must make the normal corruption check for storing an item. If successful, the Book goes to the marshalling-point pile for its **5 MP storage value**; do not add its one-point in-play value to that total. The check is meaningful because the Book has two corruption points. Because the company arrives during the Movement/Hazard Phase, that turn's Organization Phase has already passed: the Book is stored at the **next turn's Organization Phase**, not in the arrival-turn Site Phase. After a successful storage check, you may still declare the company's next movement in that Organization Phase. See the [Second Expedition workbook]({{ '/scenarios/book-journey/' | relative_url }}) for the full sequence.

This is the clearest example in the Academy of why Region Movement matters: **Moria → Goblin-gate → Blue Mountain Dwarf-hold** reaches the Dwarf-hold in two legal legs without returning to Rivendell, Lórien or Grey Havens. It is not risk-free; it replaces a Haven recovery stop with two Wilderness-heavy Hazard phases.


## Each non-Haven leg is its own Hazard phase

The Book route **Moria → Goblin-gate → Blue Mountain Dwarf-hold** is two separate movement legs, not one combined Hazard draw. For the five-Dwarf company:

| Leg | Hero draw | Solo Hazard draw | Base Hazard Limit |
|---|---:|---:|---:|
| Moria → Goblin-gate | Up to 1 | **6** | **5** |
| Goblin-gate → Blue Mountain Dwarf-hold | Up to 1 | **4** | **5** |

That is ten Hazard cards across two separate Movement/Hazard Phases, with a fresh five-card base limit in each phase. The second leg does not inherit unused slots from the first. The site path for each leg is checked separately, and the destination's normal Hazard draw number—not the number of regions travelled—sets the solo draw. The Hero hand resets to five after each company's Movement/Hazard Phase and again at End of Turn. The [Solo Deck Cycle Lab]({{ '/scenarios/solo-deck-cycle-lab/' | relative_url }}) shows how the Hazard discard and recycling work between those legs.


## Haven recovery: healed does not mean untapped

At a Haven, a wounded character heals during the Untap Phase to the **tapped** position. If the company leaves that Haven in the same turn, the character is no longer wounded but remains tapped during the next Movement/Hazard Phase. It does not return to the untapped position until a later Untap Phase. This makes a Haven a recovery option, not an instant full refresh. The [Three-Turn Expedition — Worked Solo Run]({{ '/scenarios/three-turn-expedition/' | relative_url }}) compares the extra Hazard draw for the Moria → Rivendell → Blue Mountain route with the lower-draw Goblin-gate route.

## 9C. Iron Hill — a five-region Starter path versus a four-region Region path

Iron Hill Dwarf-hold lists Lórien as its nearest Haven and has the printed site path Wilderness → Border-land → Border-land → Wilderness → Wilderness. From Lórien, that is legal Starter Movement even though the site path has five region-type symbols: the four-region maximum applies only to Region Movement. The direct path has no Shadow-land or Dark-domain, so Seized by Terror is not legal, although Cave Worm can use the named Iron Hills destination key.

A staged alternative for a **supplementary map exercise** is Lórien → Eagles' Eyrie by Starter Movement, then Eagles' Eyrie → Iron Hill by Region Movement through Anduin Vales → Grey Mountain Narrows → Northern Rhovanion → Iron Hills. Hero Eagles' Eyrie is not in the locked 15-site Location deck, so this is not a baseline campaign route. That final leg uses four regions, but it exposes Grey Mountain Narrows (a Shadow-land), making Seized by Terror legal. It also adds a separate four-card solo Hazard draw before the eight-card Iron Hill draw. The destination is a Free-hold in both cases, so Arouse Minions is not legal there.

The full route, faction-influence plan and model answer are in the [Iron Hill Dwarf-hold Expedition]({{ '/routes/iron-hill-expedition/' | relative_url }}). This example shows why you must compare the **actual site path and Hazard keys**, not just count regions or assume that a longer Starter path is automatically worse.

## Gandalf's Haven-to-Haven example — Grey Havens to Lórien

Gandalf's printed home site is **Any Haven**. If you play him at **Grey Havens** as a separate company, he can move to **Lórien** using Starter Movement because both sites are Havens and their site cards list a path to one another.

This is not Region Movement. Do not invent a named sequence of intervening regions: use the printed Haven-to-Haven site path to determine the region types exposed to creature Hazards.

It also changes the solo draw calculation:

- Lórien is the new site and is a Haven.
- Normal rules therefore use the Hazard draw number from the **site of origin**, Grey Havens.
- Grey Havens' normal Hazard draw number is 2.
- The Academy solo procedure draws **2 + (2 × 2) = 6** Hazard cards.
- A one-character Gandalf company has a base Hazard Limit of **2**.

If the five Dwarves also move to Moria in the same turn, they have a separate Movement/Hazard Phase: eight cards drawn and a base Hazard Limit of five. Do not combine the two companies' draws or limits. Gandalf's +1 corruption-check modifier does not change his company's Hazard Limit or the five-card Hero hand target.

### The Hero draw is separate from the solo Hazard draw

A route forecast should record four things, not just the Hazard side: the normal Hero draw, the solo Hazard draw, the Hazard Limit, and the site attack if entered. The Hero draw comes from the second number on the site card; the solo Hazard formula uses the first. The Hero hand is reset to five after the company's Movement/Hazard Phase.

Practise the two streams together in the [Movement Draw Lab]({{ '/scenarios/movement-draw-lab/' | relative_url }}), then use the [Expedition Planner]({{ '/routes/expedition-planner/' | relative_url }}) to record them before each journey.

### Route length does not set the Hazard draw

The number of regions travelled is used for movement legality and the company's site path; it does **not** multiply the Hazard draw. First apply the ordinary movement rule to identify the site whose dark-box Hazard number applies. A non-Haven destination uses the new site; a Haven destination uses the site of origin. Only then apply the Academy's solo formula, **2 + twice that normal number**.

For example, the Moria → Rivendell leg uses Moria's normal number of 3 because Rivendell is a Haven, so the solo draw is eight. The separate Rivendell → Blue Mountain leg uses Blue Mountain's normal number of 1 because it is a non-Haven destination, so the solo draw is four. The route may be three regions in both cases, but the draw is not based on route length.

Use the [Hazard Draw & Limit Lab]({{ '/scenarios/hazard-draw-limit-lab/' | relative_url }}) to practise this distinction and the separate Hazard Limit calculation.

See [Gandalf and the Support Company]({{ '/decks/gandalf-support-company/' | relative_url }}) for the full two-company example and [practice scenario]({{ '/scenarios/gandalf-company/' | relative_url }}).

## Great-road is not the free-movement rule

**Region Movement** is the normal movement option that lets a company travel between sites—including non-Haven sites—when the region sequence is legal. You do not have to return to a Haven after every expedition.

**Great-road** is a separate Resource short-event. It can be played at the end of the Organization Phase on a company at a Haven. It allows the Hazard side to draw up to twice the normal number of cards for that company during the Movement/Hazard Phase; at the end of the turn the company may return to the Haven where it began, with no second Movement/Hazard Phase.

Therefore:

- Great-road is a special return-to-origin option, not a general permission to move anywhere.
- The company must still make a legal movement to its destination.
- The extra Hazard draw is a serious cost.
- The Academy's working interpretation is to apply Great-road to the normal site-card Hazard draw **before** the printed solo formula. At Moria, the normal number 3 becomes up to 6; the solo draw is then **2 + (2 × 6) = 14**. The five-Dwarf Hazard Limit remains 5 and the Hero draw remains up to 2.
- The Great-road ruling confirms that the card modifies the normal site-card draw, but I found no published ruling that explicitly combines it with the solitaire formula. Treat 14 as the Academy's best-supported interpretation, not a direct solo-specific ruling.

For baseline Game 1, do not play Great-road; **keep it in the fixed Hero deck**. If drawn and not planned for a later sortie, discard it at a normal hand reset. Work through the [Great-road Solo Draw Lab]({{ '/scenarios/great-road-solo-lab/' | relative_url }}) and its [model answer]({{ '/scenarios/great-road-solo-lab/answer-key/' | relative_url }}) before using the card.

Do not confuse **not needing a Haven stop** with **using Great-road**. The former comes from legal Region Movement; the latter is a specific card with a substantial Hazard-side drawback.

## Storage checks affect the next movement

The Book of Mazarbul follow-up expedition shows why movement planning does not stop when a company reaches a site.

When the company reaches Blue Mountain Dwarf-hold, it has arrived at the site whether or not it chooses to enter during that turn's Site Phase. Book storage is an **Organization Phase** action: the earliest normal opportunity is the next turn's Organization Phase, while the company is still at the Dwarf-hold. The site-entry decision and the later storage action are separate.

Before declaring the next movement, calculate the bearer’s corruption check:

- Count every corruption point on cards the bearer controls.
- Apply the bearer’s printed corruption-check modifier.
- Decide how many other untapped characters in the same company to tap for +1 each.
- Remember that those helpers remain tapped if the company moves that turn and therefore face strikes at -1 prowess.
- Compare the cost of moving immediately with the option of delaying movement or taking a different recovery plan.

For Kíli carrying only the Book (2 CP, -1 modifier), two supporting characters guarantee the check. If Despair of the Heart remains on him, the total is 4 CP and the calculation changes. See the [Book of Mazarbul Second Expedition workbook]({{ '/scenarios/book-journey/' | relative_url }}) for the worked table.

This is a useful example of the difference between **movement legality** and **expedition quality**: a route may be legal, but the company may be in a poor condition to take it after paying for a corruption check.

## 9D. Starter Movement — Lórien to The Wind Throne

The corrected Hero Location deck now includes the **Hero version** of The Wind Throne. It lists Lórien as its nearest Haven, so a company at Lórien can move directly there using Starter Movement.

The site path is **Wilderness → Border-land → Shadow-land**. Read it as the printed site path for Hazard keying, not as a Region Movement route that must be declared with region cards.

| Item | Result |
|---|---:|
| Site-card numbers (Hazard / Hero) | 2/2 |
| Hero draw | Up to 2 |
| Normal Hazard draw | 2 |
| Solo Hazard draw | **6** |
| Five-Dwarf base Hazard Limit | **5** |
| Site automatic attack if entered | Orcs — 3 strikes at 7 |

This is a useful route because it exposes a Shadow-land and the named region Grey Mountain Narrows. Seized by Terror can target an eligible character moving through the Shadow-land; Cave Worm can use its Grey Mountain Narrows key. The route also demonstrates why region type and site type must be checked separately: The Wind Throne is a **Ruins & Lairs**, not a Shadow-hold. Arouse Denizens is the matching automatic-attack modifier; Arouse Minions is not legal there.

See the [Location Deck Legality & Wind Throne Lab]({{ '/scenarios/location-deck-legality-lab/' | relative_url }}) for the full Hazard-keying audit.

## 9E. If the company stays at its current site

A company may choose not to move. Under the ordinary rules it makes no movement-based card draw, and there is no new site path. Creature Hazards may only be keyed to the current site; Hazard events can still be played if their text permits.

The printed solitaire rule says to draw Hazards for each company using **2 + twice the normal Hazard draw**. The Academy applies this literally: no movement means a normal draw of 0, so the solo Hazard draw is **2**. The Hero player makes no movement draw. This is a textual application of the printed procedure, not a separate CoE ruling.

A scenario-specific instruction overrides the general procedure. *The Wood of Greenleaves*, for example, explicitly instructs a company remaining in Lórien to draw up to four Hazards. Do not import that special number into an unrelated game.

## 10. The four-part route declaration

Before moving, say:

> **I am going to ______ because ______.**  
> **I am using ______ Movement.**  
> **My legal route is ______.**  
> **I expect the main Hazard concern to be ______.**  
> **When I arrive, I want to ______.**

If you cannot explain the destination's purpose or the next step, reconsider the expedition.

## 11. Practice drills

For a complete worked example that joins route declaration, creature keying, support events and the Hazard Limit, complete the [Hazard Legality Workshop]({{ '/scenarios/hazard-legality-workshop/' | relative_url }}) before opening its [model answer]({{ '/scenarios/hazard-legality-workshop/answer-key/' | relative_url }}). For the case-sensitive difference between region types and site types, use the [Site-Keying Workshop]({{ '/scenarios/site-keying-workshop/' | relative_url }}) and its [model answer]({{ '/scenarios/site-keying-workshop/answer-key/' | relative_url }}).

1. **Four means four:** A → B → C → D. Count the endpoints.
2. **Five is too many:** A → B → C → D → E.
3. **No repeats:** A → B → C → B → D.
4. **Three Wilderness regions:** identify what a double-Wilderness creature could key to, then check the actual card.
5. **Named-region key:** check whether the named region is in the declared Region Movement route.
6. **Two routes, one destination:** compare exposure and future position.
7. **A long journey:** plan an intermediate stop rather than declaring an illegal five-region route.
8. **Non-Haven to non-Haven:** check Moria → Goblin-gate via Redhorn Gate → Hollin → Rhudaur → High Pass; decide whether to enter Goblin-gate or use it as a waypoint.
9. **Continue without a Haven:** check Goblin-gate → Blue Mountain Dwarf-hold via High Pass → Rhudaur → Arthedain → Númeriador, then store Book of Mazarbul at the Dwarf-hold.
10. **After the objective:** recalculate the next expedition instead of blindly pressing on.


For a complete practice run that joins route legality, Hazard exposure, Hero hand management and the decision to enter a site, use the [Hero Resource Timing Workshop]({{ '/scenarios/hero-resource-practice/' | relative_url }}) and the [Expedition Decision Lab]({{ '/scenarios/expedition-decision-lab/' | relative_url }}). The [Campaign Walkthrough]({{ '/games/campaign-walkthrough/' | relative_url }}) then joins the first Moria journey, the Haven/non-Haven choice and the Blue Mountain storage sequence.

## Worked Shadow-land route — Lórien to The Wind Throne

The Hero version of The Wind Throne lists Lórien as its nearest Haven, so a company at Lórien can use Starter Movement. Its printed site path is Wilderness → Border-land → Shadow-land. The destination lies in Grey Mountain Narrows, which is itself a Shadow-land.

This is a useful counterexample to the idea that a site's type and its region type are the same thing:

- The Wind Throne is a **Ruins & Lairs** site.
- It lies in a **Shadow-land** region.
- Seized by Terror is legal because of the Shadow-land region type.
- Arouse Denizens would be the relevant automatic-attack modifier for the Ruins & Lairs site in a future variant; Arouse Minions is not legal there.

The destination card shows Hazard/Hero draw numbers of 2/2. The solo Hazard draw is six cards (2 + twice 2). The five-Dwarf company has a base Hazard Limit of five; adding Gandalf makes it six. The site has three Orc strikes at 7 if the company enters, but that automatic attack is separate from the Hazard Limit.

A Region Movement route to The Wind Throne must still include Grey Mountain Narrows as the destination region, so the Shadow-land exposure cannot be avoided by choosing a different sequence of intervening regions. The site path determines the creature-key menu; the site draw number determines the solo draw; company size determines the Hazard Limit. Keep those three calculations separate.

The two Rivers in the baseline Hazard deck create a further route-specific problem: one Ranger must be tapped for each River. Óin is the only Ranger in the starting Dwarves. If any River remains unsatisfied, the entire Site Phase is skipped and the company cannot enter or face the site's automatic attack. Gildor, already in the active Hero deck, can provide a second Ranger if legally recruited before the expedition; tapping both Rangers allows entry but leaves them tapped for the three Orc strikes at 7. If Seized by Terror is also drawn, the Hazard player should count the untapped Rangers, River copies and Seized copies before choosing a target. With two Rangers and one River, one split is not enough; two Seized copies must split both Rangers. With two Rivers, one successful split is enough, so two Seized copies can be used sequentially against Óin if the first roll fails. If River denial is already assured or irrelevant, Dori is the higher-probability attrition target. The complete example is in the [Shadow-land Route & Seized by Terror Lab]({{ '/scenarios/shadowland-route-lab/' | relative_url }}) and its [model answer]({{ '/scenarios/shadowland-route-lab/answer-key/' | relative_url }}).

The Book of Mazarbûl is not playable at The Wind Throne. It is a Special Item playable only at Moria; the Wind Throne site lists Information and minor/major Items. Do not treat every item category as interchangeable.

## The rule to remember

**Destination first. Legality second. Site path third. Hazard forecast fourth.**

References: [Council of Elrond Official Game Rules](https://www.councilofelrond.org/rules/) (movement declaration, Region Movement, site-path declaration and creature keying); [MECCG rules by expansion](https://meccg.com/rules/by-expansion/the-wizards/) (site-entry choice and storing items).

## Movement creates the Hazard menu

The declared site path determines which region-type and named-region creature keys are available, while the destination (or origin when moving to a Haven) determines the normal Hazard draw number. Company size separately fixes the Hazard Limit for that phase. A longer route can therefore expose more creature keys without increasing the number of Hazard cards drawn. Practise the resulting decisions in the [Hazard Decision Lab]({{ '/scenarios/hazard-decision-lab/' | relative_url }}), which compares the actual Moria, Goblin-gate and Blue Mountain paths.

---

<div class="next-lesson">

**NEXT: Lesson 5 — Plan the Expedition**

Now apply movement rules to a real decision. Choose the destination, verify a legal route, forecast the Hazard exposure, and decide what condition the company should be in when it arrives.

[Open the Expedition Planner →]({{ '/routes/expedition-planner/' | relative_url }})

</div>


## Iron Hill: the same destination, different Hazard keys

Direct Starter Movement from Lórien to Iron Hill uses the printed five-symbol path Wilderness → Border-land → Border-land → Wilderness → Wilderness. It is legal because Iron Hill lists Lórien as its nearest Haven, and the four-region maximum does not apply to Starter Movement. No Shadow-land or Dark-domain appears, so Seized by Terror is illegal.

A supplementary route via Eagles’ Eyrie uses Region Movement through Anduin Vales → Grey Mountain Narrows → Northern Rhovanion → Iron Hills. This is four adjacent regions and includes a Shadow-land, making Seized by Terror legal. The staged route adds a separate Movement/Hazard Phase and four more solo Hazard draws; Eagles’ Eyrie is not in the locked 15-site first-play Location deck. The [Iron Hill River & Seized by Terror Lab]({{ '/scenarios/iron-hill-river-lab/' | relative_url }}) works through the route comparison and the one-Ranger-per-River Site Phase rule.

## River and Seized by Terror: route choice changes legality, not draw volume

Compare the three routes below before declaring movement:

| Route | Movement | Solo Hazard draw | Seized by Terror |
|---|---|---:|---|
| Lórien → The Wind Throne | Starter | 6 | Legal: printed path includes a Shadow-land |
| Lórien → Iron Hill | Starter | 8 | Illegal: printed path has no Shadow-land or Dark-domain |
| Eagles’ Eyrie → Iron Hill | Region | 8 | Legal: Grey Mountain Narrows is a Shadow-land |

The direct Iron Hill route and the Eyrie-to-Iron-Hill leg both draw eight solo Hazards because Iron Hill's normal Hazard draw is three. The route changes which creature/event keys are legal; it does not multiply the draw. Eagles’ Eyrie remains a supplementary map exercise outside the locked 15-site Location deck.

Before moving, count the Rangers who will still be untapped at the beginning of the Site Phase. One River needs one Ranger; two Rivers need two. If Seized by Terror can be played, ask whether splitting one Ranger would actually leave too few Rangers. The [Ranger Capacity & River Denial Lab]({{ '/scenarios/ranger-capacity-lab/' | relative_url }}) works through the six- and eight-card draws and the exact one- versus two-Ranger probabilities.


## Seized by Terror changes the company, not the declared route

A successful Seized by Terror does not rewrite the site path or send the target to the nearest Haven. The target splits into a different company and immediately returns to the **site of origin** for the movement being resolved. The original company continues along its declared route and keeps the Hazard Limit fixed at the value set at the start of its Movement/Hazard Phase.

For route planning, record three separate things:

1. **The route's Hazard keys** — Seized by Terror is legal only if the moving company's site path includes a Shadow-land or Dark-domain.
2. **The character who is split** — the target returns to the origin; check whether this removes the company's only Ranger or separates a follower from its controller.
3. **The objective at the destination** — the returned company cannot take Site Phase actions that turn, while the company that continues may still enter if it can satisfy River and other site requirements.

The split-off character does not receive a separate Movement/Hazard Phase, Hazard draw or new Hazard Limit. For the full aftermath, carried-card rules, follower control, regrouping and the Promptings of Wisdom exception, use the [Seized by Terror — Aftermath & Regrouping Lab]({{ '/scenarios/seized-terror-aftermath-lab/' | relative_url }}).


A successful return to site of origin also has a site-card safeguard: if the origin site card has already left play, CoE Digest #125 Q6 requires it (or the resource card acting as the site) to return to play in the same orientation, even from the discard or out-of-play pile. This is why the return effect is not treated as an ordinary loss of the site card. See the [Seized by Terror — Aftermath & Regrouping Lab]({{ '/scenarios/seized-terror-aftermath-lab/' | relative_url }}).


## Return-route example — Blue Mountain Dwarf-hold to Rivendell

After storing Book of Mazarbûl at Blue Mountain Dwarf-hold, you can return directly to Rivendell by Region Movement:

**Númeriador → Arthedain → Rhudaur**

This is a legal three-region route. The Hero Region cards show the required adjacencies, and all three regions are Wilderness. The fact that Blue Mountain Dwarf-hold lists Grey Havens as its nearest Haven restricts the relevant Starter Movement choice; it does not prevent a legal Region Movement to Rivendell.

Compare the two options:

- **Direct Region Movement to Rivendell:** one phase, three Wilderness regions, normal Hazard draw from the Blue Mountain origin (1), solo Hazard draw **4**, Hero draw up to **1**.
- **Starter Movement via Grey Havens:** first leg Blue Mountain → Grey Havens uses the Blue Mountain origin draw (1), solo draw **4**; the later Grey Havens → Rivendell leg uses Grey Havens' origin draw (2), solo draw **6**. Total: two phases and **10 Hazard cards**.

The direct route exposes Cave Worm through Númeriador and Giant Spiders through double Wilderness. The first Starter leg exposes Cave Worm but not Giant Spiders; the second exposes Giant Spiders but not Cave Worm. Neither route contains a Shadow-land or Dark-domain, so Seized by Terror is not legal.

**Teaching point:** a nearest-Haven relationship governs Starter Movement, not Region Movement. You can choose a different Haven by a legal Region Movement route. For the complete card-by-card comparison, see [Blue Mountain Dwarf-hold → Rivendell]({{ '/routes/blue-mountain-rivendell/' | relative_url }}) and the [Return & Haven Choice Lab]({{ '/scenarios/blue-mountain-return-lab/' | relative_url }}).

The draw numbers are based on the site of origin whenever the company moves to a Haven. The four- and six-card solo draws are separate Movement/Hazard Phases; do not combine their Hazard Limits. For a route that continues from Moria to Blue Mountain, compare the [Route Draw & Hazard Attrition Lab]({{ '/scenarios/route-draw-attrition-lab/' | relative_url }}) before deciding whether the two-card saving on the Goblin-gate route is worth giving up Haven recovery.


## 9F. Same destination, different Hazard menu — Lórien to Sarn Goriwing

Sarn Goriwing is a particularly clear comparison because both Starter Movement and Region Movement are legal from Lórien, but they do not expose the same region types.

- **Starter Movement:** use the printed Wilderness → Border-land → Wilderness → Wilderness path. It contains no Shadow-land or Dark-domain.
- **Region Movement:** Wold & Foothills → Anduin Vales → Southern Mirkwood → Heart of Mirkwood. This is four adjacent regions and includes the Dark-domain of Southern Mirkwood.

The destination is a **Shadow-hold** in a **Wilderness** region. That site type does not make Seized by Terror legal. The card requires a moving character to pass through a Shadow-land or Dark-domain region. Therefore Seized by Terror is illegal on the Starter path and legal on the Region Movement path.

The normal Hazard draw is 2 on both routes, so the solo Hazard draw is six on both routes. The five-Dwarf Hazard Limit is also five on both routes. The Region Movement path is not more dangerous because it draws more cards; it is more dangerous because it makes two additional Seized by Terror copies legal.

The site is a useful destination for Durin's Axe or Hauberk of Bright Mail. It has an Orc automatic attack of three strikes at 5 if entered, separate from the Hazard Limit. Óin is the starting company's only Ranger, so a successful Seized by Terror against him can make River impossible to cancel and deny the Site Phase.

For the full card-by-card audit, see [Lórien → Sarn Goriwing]({{ '/routes/sarn-goriwing/' | relative_url }}) and complete the [Sarn Goriwing Route & Hazard Lab]({{ '/scenarios/sarn-goriwing-route-lab/' | relative_url }}) with its [model answer]({{ '/scenarios/sarn-goriwing-route-lab/answer-key/' | relative_url }}).

## Site-path example — why Watcher in the Water is not a Moria-only threat

A route's site path can make a creature legal even when the destination is not the site named on the creature.

**Watcher in the Water** has the keys `{w}{w}{c}` and the text also permits it at Moria. Read those as alternatives: two Wilderness regions, or a Coastal Sea, or the explicit Moria permission. It does not need two Wilderness regions and a Coastal Sea together.

Examples:

- **Rivendell → Moria:** Rhudaur, Hollin and Redhorn Gate are three Wilderness regions. Watcher is legal by double Wilderness (and it also has the Moria permission).
- **Moria → Goblin-gate:** the four-region path is all Wilderness, so Watcher is legal even though the destination is not Moria.
- **Goblin-gate → Blue Mountain Dwarf-hold:** the four-region path is all Wilderness, so Watcher is legal.
- **Blue Mountain → Grey Havens by Starter Movement:** the printed path is Free-domain → Wilderness. Only one Wilderness appears, so Watcher is not legal by that key; there is no Coastal Sea and the destination is not Moria.
- **Grey Havens → Rivendell by Starter Movement:** the printed path is Wilderness → Wilderness → Free-domain. Watcher is legal by double Wilderness.
- **Lórien → Sarn Goriwing:** both the printed Starter path and the alternative Region Movement path contain at least two Wilderness regions, so Watcher is legal on either route.

This is why you must count repeated region symbols rather than reading the symbols as a single combined checklist. The official rule says that repeated copies of a region-type symbol require at least that many matching regions in the site path; a different symbol on the same creature card can be another legal key. Check the [Route Exposure Matrix]({{ '/scenarios/route-exposure-matrix/' | relative_url }}) and practise with the [Creature Keying & Defence Lab]({{ '/scenarios/watcher-neeker-lab/' | relative_url }}).

## 9. Route-planning worked audit — legality, exposure and draw are three different checks

Use this before every first-play expedition. It prevents a common planning error: treating the route, the creature-keying path and the number of cards drawn as though they were one rule.

### Example: Rivendell to Moria

| Check | Answer |
|---|---|
| Origin and destination | Rivendell (Rhudaur) → Moria (Redhorn Gate) |
| Is Starter Movement available directly? | **No.** Moria lists Lórien, not Rivendell, as its nearest Haven. |
| Is Region Movement available? | **Yes**, using Rhudaur → Hollin → Redhorn Gate, subject to the Region cards' adjacency. |
| Region count | **3**. Both endpoint regions count toward the four-region maximum. |
| When is the route's site path declared? | After the new site is revealed in the Movement/Hazard Phase. |
| What does that site path determine? | Which region types and named regions can satisfy creature keys, subject to each card's exact text. |
| Which site's number determines the normal Hazard draw? | **Moria**, because it is a non-Haven destination. The route's length does not change that number. |
| Does the route change Moria's automatic attack? | No. The site's printed automatic attack is resolved only if the company enters during its Site Phase. |

The Academy's solo draw formula is applied only after the normal rules identify the relevant site's Hazard number. In this example, Moria's normal Hazard number is 3, so the Academy's selected procedure draws 2 + (2 × 3) = **8** Hazard cards. The five-Dwarf company's base Hazard Limit is **5**. Eight cards drawn does not mean eight cards can be played.

### Compare a different legal route to the same destination

A route is not a promise that the printed site path on the destination card must be copied verbatim when using Region Movement. The official rules distinguish the movement declaration from the site path declared when the new site is revealed. A Region Movement site path may differ from the site's printed path, but it must have been a legal movement when declared in the Organization Phase.

This gives the Hero player a meaningful tactical choice: compare the legal region sequences for their creature-key exposure, not merely their number of regions. It does **not** let you wait until after seeing the Hazard hand and invent an advantageous route. The route must already have been capable of being legal at declaration.

### Four-question route audit

Before revealing the destination, write down:

1. **Legal movement:** Can the destination be reached by the movement type declared, using the actual adjacency information and no repeated region?
2. **Declared site path:** Which region sequence will be declared, and which region types and names does it expose?
3. **Draw and limit:** Which site supplies the normal Hazard draw number, what does the Academy solo procedure produce, and what is this company's separate Hazard Limit?
4. **Arrival decision:** What is the objective, what automatic attack waits at the site, and can the company afford to enter in its likely condition?

### Practice: identify the incorrect statement

A five-Dwarf company moves from Rivendell to Moria by Region Movement using Rhudaur → Hollin → Redhorn Gate.

- A. The route has three regions, including both endpoints.
- B. The company declares its site path after Moria is revealed.
- C. Choosing a different legal Region Movement path changes Moria's printed normal Hazard draw number.
- D. The solo Hazard draw and the Hazard Limit are separate quantities.

**Answer: C is incorrect.** The site card being moved to determines the normal Hazard draw for this non-Haven destination. A different legal Region Movement path can change creature-key exposure, but it does not change Moria's printed draw number. Under the Academy's solo procedure, the draw is then calculated from that normal number; the company's Hazard Limit is calculated separately.

**Rules reference:** [Council of Elrond Official Rules — 2.II.7 and 2.IV.ii, 2.IV.v, 2.IV.vii](https://councilofelrond.org/rules/). The rules expressly distinguish valid movement, the declared site path, the site used for drawing, creature keying and the Hazard Limit. The doubled solo draw is an Academy solitaire procedure, not the standard multiplayer draw rule.
