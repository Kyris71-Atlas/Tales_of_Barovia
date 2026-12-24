# Barovia World Scanner — Development handoff for Grok

**Assignment for Grok** — Build, debug, test and deliver a working local scanner for Christopher’s Minecraft Bedrock Survival world, Barovia. The save is named **Crawler**. Start with a working scan from a copied save through to a readable report. Continue through the acceptance tests below. A design proposal alone leaves the assignment unfinished.

Christopher runs the scanner on his PC. The scanner does the repetitive work. Atlas (ChatGPT) reads a short report, investigates exceptions and recommends what to do in game. Christopher should also be able to answer routine questions without either assistant.

Use the [Barovia chat handoff](https://github.com/Kyris71-Atlas/Tales_of_Barovia/blob/main/Barovia_Chat_Handoff.md) for historical context. New scan evidence takes precedence. Never hard-code previous findings as current results.

## What success looks like

After saving and exiting Minecraft, Christopher runs one launcher, selects a consistent world copy and opens **Security_Report.md**. Within one screen he should see scan coverage, urgent findings with coordinates, changes since the last good scan and anything the scanner could not verify. He can send that file alone to Atlas. Full records stay local and are searchable on demand.

Optimize for small, accurate reports. Record report size, input size, scan duration and records examined. Measure reductions in data sent to chat. Do not promise a percentage reduction in plan usage.

## 1. Protect the world

- Target Windows first. Provide a simple launcher, a repeatable command line and clear setup instructions. Choose a maintained Bedrock-compatible reader and document supported versions, dependencies and licenses.
- Accept a copied world folder containing level.dat and db/. Support a db-only snapshot with explicit metadata gaps. Allow selection of a fresh snapshot each run. Never assume a fixed installation path.
- Treat every selected source as immutable. Refuse output or cache paths inside it. Never open a live game database for writing, repair it, compact it or delete its locks. If a reader writes files on open, use an isolated disposable duplicate. Stop on locked or changing input and explain how to make a consistent copy.
- Keep saves, reports, caches, logs, names, identifiers, seeds and machine paths local by default. No telemetry, cloud processing or automatic GitHub publishing. Use synthetic fixtures in public code. Keep the existing chronicle and inventory pages intact.
- Stage each run separately. Check source hashes before and after. On a failed or partial scan preserve the last good baseline and clearly label any partial output. Never show an old report as the new result.

## 2. Read the save correctly

1. Identify save and storage versions when available. Use Bedrock LevelDB compression support and little-endian NBT where applicable. Document unsupported formats. Resolve the current logical keyspace, including log updates and deletions. Never concatenate every old table as if all records were current.
2. Read world metadata, dimensions, chunk and subchunk records, block palettes and states, block entities, player data, village data and actors. Validate current actor references, including digp and actor records where present. Deduplicate by stable identity. Report orphan records separately.
3. Preserve stable IDs as strings to avoid numeric precision loss. Keep raw positions and derived block coordinates separate. Use floor for negative coordinates. Document any conversion to standing feet. Distinguish a floor block at Y95 from feet at Y96.
4. Track coverage by dimension, region and data type. Unknown terrain stays unknown. Missing chunks, unreadable records or an unsupported schema must never silently become air, zero villagers or an all-clear.
5. Keep region names, boundaries, watchpoints, expected residents and alert thresholds in editable local configuration. Separate search areas from verified perimeters. A point alone cannot establish whether an entity is inside a wall.

## 3. Answer the questions we actually ask

| Area | Required evidence and behavior |
| --- | --- |
| Personnel | Count villagers by settlement, show arrivals, transfers and missing observations. Track stable identity, profession, tier, XP, health, bed and workstation links. Show claimed, unclaimed, conflicting and unknown separately. Distinguish verified links from nearby candidates. |
| Library | Show each librarian’s offers, enchantment, level, inputs, displayed or stored price and tier when available. Label locked offers and uncertain discounts. Distinguish a bookshelf from an enchanted book. Never infer a purchase from an available trade. |
| Animals and defenders | Track Chip by stable ID once confirmed, with name, location, sitting state and health. Include iron golems, trapped defenders and nearby polar bears. Treat a bear sighting as an observation. A missing record alone cannot establish death. |
| Hostiles | List saved positions, type, equipment when known, nearest protected point, distance and evidence of access. Distinguish surface, cave, roof and water threats. Prioritize danger to residents over raw mob totals. |
| Terrain | Inspect doors, gates, fences, snow steps, overhangs, water exits, drops and headroom. Use actual block states. Bound route searches by region and explain movement assumptions. Label uncertain routes as possible and include the blocks to inspect. |
| Inventory | Search player inventory, chests, barrels, hoppers and other supported storage by item. Return quantities, container type, dimension and XYZ. Avoid double-counting paired chests. Preserve enchantments, durability and custom names. Use item-specific stack sizes. |
| Construction | Compare blocks within selected boundaries. Report additions, removals and replacements by material, plus floor and standing heights. A difference between snapshots cannot identify who placed a block. |

## 4. Start with these regression scenarios

These Overworld coordinates are historical inspection points. Confirm them against the selected save. Ask Christopher for boundaries only when a task actually needs them.

| Site | Initial check |
| --- | --- |
| Barovia | Inspect water around 29 58 93 and potential exits at 17 63 92 and 17 63 93. Determine whether there is evidence of a route into the village. |
| Emberroot Hollow | Deep Library center -1308 60 1196. Check the four previously recorded villagers, beds, lecterns and threats near the entrance around -1308 66 1192. |
| Construction HQ | Chip’s rug -99 119 -7, cottage door -101 119 -6 and gate -101 119 -2. Look for the six historical ceiling barrels. |
| Castle Moonstar | X -58 through -48, Z -14 through 0. Check the Y95 floor and east approach for unsafe drops before bridge construction. |
| Ironworks | Inspect the platform around X 21 through 43, Z 290 through 310. Check resident links and golems in intake channels. |

A previous census counted 81 villagers across six locations. Explain differences through stable IDs and coverage. Never force a new count to match.

## 5. Output contract

Use one directory per scan. Write UTF-8 Markdown and valid, versioned JSON. Keep the following filenames stable.

| File | Contents |
| --- | --- |
| Security_Report.md | Default human and Atlas handoff. Include scan ID, comparison ID, coverage, priority findings, changes, unresolved risks and next inspection steps. |
| World_Summary.json | World identity, schema and scanner versions, scan time in UTC, game day if verified, source fingerprint, scope, counts, warnings and performance. |
| Personnel.json | Residents, defenders and tracked pets, with trade data and links to workstation records. |
| Workstations.json | Beds and job sites, ownership evidence and conflicts. |
| Hostiles.json | Sightings and threat assessments with supporting coordinates. |
| Inventory.json | Item totals, storage locations and player inventory kept distinct. |
| Terrain.json | Bounded terrain findings, barriers, route evidence, elevation and coverage gaps. Keep raw block arrays local outside the report. |
| Changes.json | Baseline and current IDs, differences, persistent findings, resolved findings and inconclusive observations. |

Each JSON file carries schema_version, scan_id, world_id and coverage. Use dimension plus [x, y, z] for locations. Use null with a reason for unavailable fields. Sort records consistently. Provide schemas and validated examples. Support filtered export by settlement, finding, item or entity without repeating a scan.

Example finding using **synthetic data** for a parser test

```json
{
  "finding_id": "fixture-gate-01",
  "category": "perimeter",
  "priority": "high",
  "status": "new",
  "dimension": "overworld",
  "xyz": [10, 64, 20],
  "observed": "Fence gate open",
  "inference": "Possible entry route",
  "confidence": "possible",
  "action": "Inspect the approach and close the gate.",
  "evidence": ["gate state open", "outside approach partly unscanned"]
}
```

Aim for under 500 words in the routine report. Group repeated findings and link to local details. Always disclose critical issues and incomplete coverage. Include persistent high-priority risks even on quiet days. Say “no changes detected in scanned areas” only when supported. Do not generate unsafe teleport destinations.

## 6. Compare scans efficiently

- First complete run establishes a baseline. Subsequent runs compare against the most recent successful compatible snapshot of the same world. Allow manual selection of an older baseline. Refuse ambiguous or cross-world comparisons.
- Match entities by durable ID and blocks by dimension and position. Detect transfers separately from arrivals and losses. Mark records outside current coverage as unobserved. Close an alert only when current evidence supports resolution.
- Start with a correct full scan and compact differences. Then cache unchanged logical records or chunks where reliable. Invalidate affected neighboring route checks and linked records. Recompute when scanner rules, format or region configuration changes. Retain a full-rescan option.
- Provide a local search for questions such as “Where are my fence gates?”, “Which librarian sells Unbreaking III?” and “What changed at Emberroot?” Return just the matching records with scan time.

## 7. Acceptance tests Grok must run

| Test | Pass condition |
| --- | --- |
| Source integrity | Original file list and hashes remain unchanged after success, failure and cancellation. |
| Repeatability | Two scans of identical input produce no gameplay changes. Ignore runtime metadata in comparisons. |
| Bedrock edge cases | Fixtures cover negative coordinates, duplicate and stale actors, deleted records, missing chunks and an unsupported record version. |
| Personnel | Moving one villager produces one transfer. Removing coverage produces an unknown observation. A nearby lectern alone cannot prove ownership. |
| Security | Opening a gate raises a finding. Closing it resolves that finding. An isolated cave mob and a reachable surface mob receive different assessments. |
| Storage | A paired chest, a ceiling barrel and a player stack produce correct independent and combined totals without duplication. |
| Recovery | A corrupt or incomplete snapshot cannot replace the baseline. A different world cannot silently reuse it. |
| Efficiency | Cached and full scans agree on gameplay results. Report measured timings and file sizes on the same input. |
| Usability | A clean Windows setup can run the documented launcher and read the report without an AI account or API key. |

## 8. Delivery back to Christopher and Atlas

Deliver source, launcher, dependency versions, setup and troubleshooting instructions, editable configuration, schemas, synthetic test fixtures, automated tests and a sample report. Include a short test ledger showing pass, fail or untested with evidence. Explain how to back up or reset the scanner baseline without touching the game.

Build the first working version around safe input, coverage, a personnel census, hostile sightings and a compact report. Then complete the remaining modules and comparisons. If a Bedrock save or Windows machine is unavailable, continue with fixtures and explicitly flag outstanding real-world validation. Request only the smallest missing sample needed, privately.

For review, return the compact report, test ledger, known limitations and instructions for the next run. Christopher should never need to upload his entire world for a routine sweep.
