# Barovia World Scanner | v0.1.0 audit and next revision

**Grok, use this as the regression checklist for your next build.** Keep the existing reader and compact report. Fix the health interpretation first, then add the missing checks below. Run the revised scanner against the same private snapshot and return the results to Christopher.

**Disposition — conditional acceptance.** Basic counts passed. The report alone cannot yet support a full security or personnel review. Most gaps were disclosed by v0.1.0. The statement that villager health was absent needs correction.

[Original development brief](./Barovia_World_Scanner_Grok_Handoff.md) · [World context](./Barovia_Chat_Handoff.md)

## Evidence and scope

- Report scan ID `20261225T040234Z`, folder `122426-2259`, fingerprint reported as `033e65296f9a`. The report identifies Crawler, Day 388. The supplied database subset did not include level.dat for an independent header check.
- Current snapshot uses CURRENT pointing to MANIFEST-008863, tables 009457–009462 and log 009455. Earlier independent comparison uses MANIFEST-008653, tables 008800–008805 and log 008798. Do not assume this earlier snapshot is the prior scan ID printed by BWS.
- Atlas independently read the supplied table and log records, resolved latest sequences and deletions, decoded actors and village links, and sampled terrain and block states. This is a comparison of data and report output. Scanner source code and runtime safety were outside the audit.
- Coordinates below are Overworld X Y Z. Actor locations use floored feet. All observations describe saved state. These values belong in private regression tests only. Never build them into production logic.

## Preserve the passing results

| Metric | Expected |
| --- | ---: |
| Live keys / deleted keys | 33,450 / 170 |
| Overworld chunk columns | 4,737 |
| Subchunk keys / block-entity keys | 11,479 / 3,696 |
| Actor records / distinct indexed actors | 509 / 503 |
| digp keys / dangling IDs | 1,159 / 0 |
| Villagers / villagers with recipes | 84 / 67 |
| Librarian trade tables / no trade table | 20 / 17 |
| Iron golems / cats / wolves | 5 / 12 / 1 |
| Creeper records / indexed creepers | 18 / 17 |

The independent decoder read 13,077 block entities from the 3,696 keys. Keep key counts and decoded object counts separate. The report’s 0.5-second duration was self-reported. Measure again after adding the new checks.

## P1 — Correct interpretation and confidence

### 1. Health, pet state and access points

Read the actor’s `Attributes` list and find `Name = minecraft:health`. Preserve Base, DefaultMax and any explicit Current separately. Record missing fields as null with a reason. Do not convert a missing Current into zero or claim confirmed full health from Base alone.

- All 84 villagers have Base 20 and DefaultMax 20. None has an explicit Current in that attribute.
- Chip is a tamed wolf at `-104 119 -11`. Base 40, DefaultMax 40, Current absent, Sitting 0. Flag that he is not seated. Distinguish false from missing.
- The dark oak door at `-101 119 -6` and spruce fence gate at `-101 119 -2` both have open_bit 0. Report both closed. Read the correct door half and flag inconsistent halves.
- Test a synthetic injured actor, an actor with no health attribute, and a wolf with unknown sitting state.

### 2. Separate entity records from indexed sightings

Join actorprefix keys to digp references. Count each actor once, report dangling references and preserve unindexed records in a separate review list. An absent index is insufficient evidence of either death or current presence. Do not let an unindexed actor silently elevate a confirmed threat count.

| Unindexed record | Saved location |
| --- | --- |
| Creeper | -1321 34 1182 |
| Bee | -33 78 112 |
| Salmon | 15 59 29 |
| Wandering trader | -247 107 199 |
| Trader llamas | -252 108 204 and -251 107 205 |

Expected totals include two trader records, one indexed. The Emberroot creeper belongs in the uncertain list. Surface unfamiliar identifiers rather than burying them in “other.” The indexed `minecraft:frostbite` at `-496 62 -215` has a melee-mode definition. Flag for classification until its threat behavior is verified.

### 3. Resolve village links by ID

Read VILLAGE_*_POI records. Join VillagerID to actor UniqueID without losing integer precision. In this snapshot type 0 points to beds, 1 to bells and 2 to job sites. Verify the target block. Retain duplicates and conflicting claims for review. Keep a missing link distinct from an unreadable record or inaccessible block.

| Expected result | Count |
| --- | ---: |
| Bed and job-site links | 59 |
| Bed only, ignoring bell links | 22 |
| Neither bed nor job-site link | 3 |
| Total bed links verified against bed blocks | 81 |
| Librarians with lectern links | 17 of 20 |

Inspect the three librarians without recorded lectern links at `66 67 92`, `64 63 106` and `34 63 62`. Missing links warrant a restocking check. They do not establish a failed restock.

The villagers without recorded bed links are at `71 69 93`, `27 63 106` and `-479 13 98`. Include the last one even though it is far outside the configured circles.

## P2 — Explain changes and prioritize threats

### 4. Personnel and comparison

Use durable IDs and compatible snapshots. The earlier 81 villager IDs all remain. The current total is 84. Exactly three IDs were added. Verify these matches without inferring births or transfers solely from position.

| New record | Expected evidence |
| --- | --- |
| Nitwit at 69 63 100 | Bed at 59 63 85. Consistent with Junior’s transfer, identity unconfirmed. |
| Librarian at -1296 60 1198 | Bed at -1314 60 1202, lectern at -1296 60 1199, zero trade XP. |
| Baby at -1307 60 1200 | IsBaby 1, negative Age, linked to the upstairs bed at -1312 64 1196. |

World totals include six Nitwits and one baby. Emberroot has five librarians, five linked lecterns, six linked beds, one baby and zero Nitwits. Preserve age, profession, trade-table availability and job-site linkage as separate fields. The 17 missing trade tables do not imply 17 unemployed adults.

Show settlement affiliation separately from search-circle membership. The 43 villagers outside the circles are not automatically escapees. Retain persistent risks, mark lost coverage as unobserved and never advance the baseline after an incomplete run.

### 5. Terrain and security

Keep the existing radius search as a first pass. For each nearby actor report index status, vertical offset, overhead block and evidence for a route to the protected area. Use bounded terrain checks. Distinguish canopy from solid cover. Neither overhead stone nor proximity proves whether a path exists.

| Area | Expected assessment |
| --- | --- |
| Construction HQ | 13 nearby hostiles. Twelve have stone overhead. The skeleton at -86 110 17 has oak leaves overhead. Highlight it for inspection without declaring a breach. |
| Emberroot | Indexed zombie at -1316 38 1194 below dripstone, indexed skeleton at -1291 63 1218 beneath leaves, unindexed creeper at -1321 34 1182 beneath stone. |
| Castle Moonstar | Creeper at -82 86 -18 beneath stone. Route unknown. |
| Barovia water | Zombie at 42 33 98 beneath stone. No confirmed surface incursion from this observation. |
| Ironworks | Zombie at 48 37 303 and zombie villager at 48 37 304 have andesite overhead. |

Deduplicate overlapping search circles by actor ID and retain all affected watchpoints. Missing subchunks must not silently become verified air. Test an open gate, a closed gate, a blocked cave and an incomplete route.

## P3 — Finish the requested local lookups

- Export individual trade recipes, enchantments, level, tier, availability, costs and uses. Label stored prices separately from observed discounts. Show bookshelves and enchanted books distinctly.
- Decode player and container inventories. Test paired chests, ceiling barrels, hoppers and duplicate records. Return item totals with locations and scan time.
- Keep report generation offline. Make detailed records available through filtered local exports so routine reviews need only Security_Report.md.

## What to return for review

1. Updated scanner, version number, changelog and Windows run instructions.
2. A fresh Security_Report.md from the same snapshot, ideally under 500 words, with per-module coverage, urgent findings, unresolved risks and comparison ID.
3. A test ledger with expected value, observed value, pass/fail/untested and evidence for each check. Include an identical-input rerun with zero gameplay changes, a failed-scan recovery test and source integrity checks.
4. Measured runtime, input size and report size. Keep the original save, raw actor IDs, private logs and machine paths out of public commits.

If the private snapshots are unavailable, proceed with synthetic tests and mark real-save checks untested. Report remaining limitations explicitly. A module that counted keys without interpreting their values must say so even if the database read completed successfully.
