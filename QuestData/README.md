# Spanish Dictionaries: quest data

Spanish (Spain and Latin America) quest text bundled in this dictionary pack, in the same shape as Dictionary-DE's QuestData: explicitly selected source-reference libraries (`WordHunterWoW_QuestSources`), never merged into native quest buckets. The esES native Classic bucket holds 4425 records from pfQuest 104f35678ca39ab1fb78b655f815cc7016f5e0c8 (no pfQuest dataset exists for esMX); Classic texts are seeded into the Forever bucket as an explicit compatibility fallback.

Reference libraries in this pack:

- `multilanguage-classic-master` [esES]: 4985 records from https://github.com/rubenzantingh/MultiLanguage@949eae38ce2764df383a40f272308fb5e2e6ffa8 `Database/Quests/esES.lua` (20 Lua chunks)
- `multilanguage-tbc` [esES]: 6626 records from https://github.com/rubenzantingh/MultiLanguage@fe999319f2c9c4c3cdd1bc60c8ae711c079b175f `Database/Quests/esES.lua` (27 Lua chunks)
- `multilanguage-retail` [esES]: 44825 records from https://github.com/rubenzantingh/MultiLanguage-es@01e634fa80fbd3d2fb6dbc8b9dc08c59e1fe599f `Database/Quests/quests.lua` (180 Lua chunks)
- `multilanguage-mop-classic` [esES]: 15879 records from https://github.com/rubenzantingh/MultiLanguage-es@43f9fbd8d6ef431bbee0c8b38069f29438f2e21d `Database/Quests/quests.lua` (64 Lua chunks)
- `multilanguage-classic-master` [esMX]: 4289 records from https://github.com/rubenzantingh/MultiLanguage@949eae38ce2764df383a40f272308fb5e2e6ffa8 `Database/Quests/esMX.lua` (18 Lua chunks)
- `multilanguage-retail` [esMX]: 37217 records from https://github.com/rubenzantingh/MultiLanguage-mx@1c58eb50ff1983c6852e0573943610199609745c `Database/Quests/quests.lua` (149 Lua chunks)
- `multilanguage-mop-classic` [esMX]: 13790 records from https://github.com/rubenzantingh/MultiLanguage-mx@d48133fa10b045b29203d0e061cbab1f44852f70 `Database/Quests/quests.lua` (56 Lua chunks)

Wrath and Cataclysm reference libraries are not included yet (no verified snapshots were bundled in this pass); the Retail library covers those quest IDs with their current text. Objective text is `sourceObjective` unless the bundled Classic corpus corroborates the exact text. Chunks are flavor/version guarded, hold at most 250 records, and load in `.toc` order. Exact source revisions, SHA-256 hashes, counts and exclusions are in `source-manifest.json` (per-locale sections). See `NOTICE`.
