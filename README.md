# QuestWordHunter — Spanish Dictionary

Learning Spanish from quests is great until every second sentence sends you to a translator.

This is a ready-made Spanish→English glossary built from real quest text, so the words you click already have a meaning waiting. **96,831 words for European Spanish and 95,261 for Latin American.**

Both variants are included and the right one is picked automatically.

## Install

Unzip into the `Interface\AddOns\` folder of your game (`_retail_`, `_classic_era_` or `_forever_`) and restart the game.

You need:

- [QuestWordHunter](https://github.com/Ironship/WordHunterWoW) **1.22.6 or newer**
- Target language set to **Spanish (EU)** or **Spanish (MX)**

Words stay in the pack and are not copied into your saved data. Change any translation you like — your version wins, and **Reset to dictionary** brings this one back.

This dictionary is read only when its language is the one you are learning, so having several packs installed costs no memory for the others. QuestWordHunter loads it at login, or the moment you pick the language in its settings. A pack installed or updated while the game is running needs a restart to be noticed, and it needs QuestWordHunter 1.22.6 or newer: an older one never loads it.

## Good to know

These translations are machine-made. They will get you through a quest, but expect the odd word to be off — a name translated literally, or the wrong sense of a word that has several. Fix any of them as you go; your edit sticks.

**672 words for European Spanish and 452 for Latin American were added on 2026-11-14** (411 and 304 ordinary words and 261 and 148 names) from a second pass over the Spanish quest text in MultiLanguage, which found words the dictionary did not have yet. Only single words were taken; no sentence is shipped. These glosses are machine translations and have not been read through by hand, and the names are kept as they are.

**1,813 more words for European Spanish and 1,525 for Latin American were added on 2026-11-14** from the item, spell and NPC descriptions in MultiLanguage (ordinary words such as terms of equipment and spell effects; the names of items, spells and NPCs were not taken). These glosses are machine translations too and have not been read through by hand.

**18,033 words for European Spanish and 17,029 for Latin American were added on 2026-12-20** from a rebuilt corpus: the current MultiLanguage Spanish quest and entity text (Retail, Classic Era, Burning Crusade Classic for esES, and Mists of Pandaria Classic), tokenised the same way as the rest of the dictionary. Every word the corpus contains now has an entry, except source artifacts (run-together tokens from missing spaces in the scraped data) and English residue that leaked into the Spanish files, which were left out on purpose. The 1,500 most frequent new words in each variant were read through and corrected in context; the rarer ones were glossed from dictionary lookups (Wiktionary, MUSE) and machine translation, in that order. In the same pass, the existing entries whose gloss was identical to the Spanish word were audited: 29 (esES) and 48 (esMX) were corrected, and 403 (esES) and 409 (esMX) were removed as English residue.

The [German pack](https://github.com/Ironship/WordHunterWoW-Dictionary-DE) is the one that has been checked by hand, word by word.

The pack also bundles a quest library (see QuestData/README.md): native Classic Era Spanish (Spain) quest text from pfQuest, plus MultiLanguage reference libraries for Retail, Classic, TBC and Wrath (esES), Cataclysm and MoP Classic in both variants that you can select in the quest browser. They never replace the text your client actually shows.

The pack also bundles Classic entity references (see EntityData/source-manifest.json): item, spell and NPC names with their tooltip text and NPC roles in both Spanish variants and English, from the same pinned MultiLanguage Classic snapshot as the German pack. They are static learning references and never replace the names your client shows.

## Other languages

There are packs for [French](https://github.com/Ironship/WordHunterWoW-Dictionary-FR), [Italian](https://github.com/Ironship/WordHunterWoW-Dictionary-IT) and [Portuguese](https://github.com/Ironship/WordHunterWoW-Dictionary-PTBR) too.

Want English quest text beside the original as well? That is [English Quest Panel](https://github.com/Ironship/WordHunterWoW-ENPanel).

Retail 12.1, Classic Era and WoW Forever. GPL v3 — see `LICENSE`.

## Rebuild (maintainers)

Blizzard API keys in `Tools/keys.env`, then:

```
python Tools/fetch_quests.py
python Tools/build_wordlist.py
python Tools/translate_google.py
python Tools/build_dictionary_lua.py
```

Commit the generated `Data/DictionaryESES.lua` and `Data/DictionaryESMX.lua`; do not commit `Data/cache/`.
