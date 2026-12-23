# QuestWordHunter — German Dictionary

Learning German from quests is great until you spend half the session looking up *Stacheleber* and *Zuflucht*.

This is a ready-made German→English glossary built from real quest text, so the words you click already have a meaning waiting.

<img width="1399" height="1156" alt="German dictionary in the quest panel" src="https://github.com/user-attachments/assets/0368d63e-46c6-4f89-89a3-09f5dcca8bd9" />

## Hand-checked core

The original **73,863** Retail words were read against the quest sentence they appear in — not machine output. The pack now holds **165,678** entries. Its original **104,295** entries are preserved, with later incremental additions from the expanded public corpus and the November/December 2026 word waves added on top. The additions include 205 entries reviewed in their source context and 25 corrections to the earlier import. Other new entries use filtered machine glosses and unambiguous DE/EN source names; they have not all received individual human semantic review.

`Höllenhorde` is Fel Horde, not "Hell Horde". `bekommen` means to receive, never to become. `hinter'm` is "behind the", not "behind me".

## It speaks, too

Click a recorded word and hear it said. **122,049 recordings** now use the approved female voice generated locally with **Fish Audio S2 Pro**, replacing the previous Voxtral word audio. All 122,049 clips passed full decoding, mono 24 kHz format checks, file-size and SHA256 verification against the generation inventory (as of **2.0.7**, the repository ships mono **16 kHz / 32 kbps OGG Vorbis** copies so CurseForge packages under its ~1.1 GB ceiling; the original 24 kHz masters remain preserved in git history at tag `v2.0.6`).

Nine nonlexical entries remain excluded from audio generation. The 145 previously withheld word paths are now included. Dictionary translations and quest narration are unchanged.

**2,187 recordings were re-spoken on 2026-11-06** because they were cut off at the end or almost silent (for example "das", "den", "dem", "Feinde"); they were found by measuring how loud each clip is at its last 20 ms, not by listening. Ten flagged clips stayed as they were because no candidate was better. The owner approved the sound of the generated set, but the entire pronunciation corpus has not received a full human audit. See `verification/audio/fish-s2-pro-word-fixes-2026-11-06/` for the repair report and `verification/audio/fish-s2-pro-2026-10-13/` for the inventory (updated to the new hashes) and settings. Earlier audit folders describe the superseded Voxtral recordings.

**403 words were added on 2026-11-13** (268 ordinary words and 135 names) from German quest texts that were in the package or seen in game but had no entry. Each has a recording made the same way (same model, voice and settings). The glosses are machine-written from the sentences the words appear in and have not been reviewed by hand, and the new recordings passed only the technical checks (decoding, format, SHA256), not a listen. See `verification/audio/fish-s2-pro-2026-10-13/inventory.jsonl`.

**6,728 words were added on 2026-11-14** (5,419 ordinary words and 1,309 names) from the German quest, gossip and place texts in the package, MultiLanguage, Spoken and Questie, and from the quest words harvested in game. Only single words were taken; no sentence is shipped. The names of items, spells and NPCs use the official English name from the game data, matched by id; the other glosses are machine translations (Google) corrected by rules, and about 23 of them by hand, and compounds and inflected forms say so in the note. The glosses have not been reviewed word by word, and the new recordings passed only the technical checks (decoding, format, SHA256), not a listen. A further 3,187 candidates were left out because they have no recording yet. Same model, voice and settings as above; see `verification/audio/fish-s2-pro-2026-10-13/inventory.jsonl`.

**7,008 more words were added on 2026-11-17** (6,240 ordinary words and 768 names): 3,099 of the candidates that had been left out on 2026-11-14 because they had no recording yet, and 3,909 new ones from the German text of the retail client's data tables (spell, aura and item descriptions, what NPCs say, quest objectives and achievement descriptions) that occurs at least five times. Only single words were taken; no sentence is shipped. The glosses are machine translations (Google) corrected by rules for game terms (for example Teufel- is fel, not devil) and about 50 of them by hand; they have not been reviewed word by word, and the new recordings passed only the technical checks, not a listen. Same model, voice and settings as above; see `verification/audio/fish-s2-pro-2026-10-13/inventory.jsonl`.

**6,786 more words were added on 2026-11-18** (6,206 ordinary words and 580 names): the words of the same retail text that occur two to four times. Their glosses are machine translations too, with the same rules for game terms; only the most frequent group was read through by hand (about 30 corrections), and the recordings passed only the technical checks, not a listen. Same model, voice and settings as above; see `verification/audio/fish-s2-pro-2026-10-13/inventory.jsonl`.

**6,960 more words were added on 2026-12-14** (6,576 ordinary words and 384 names): 3,904 from German Forever data (wago.tools build 1.60.1.71346, Efficient Games Forever data, and text harvested in game) and 3,056 from Retail 12.1.7 data tables on wago.tools (build 12.1.7.71401). Only single words were taken; no sentence is shipped. The glosses are machine translations (Google) corrected by rules for game terms (126 rule fixes), 398 genitive proper-name resolutions, and 176 hand corrections; they have not been reviewed word by word, and the new recordings passed only the technical checks (decoding, format, SHA256, trailing-silence check), not a listen. Same model, voice and settings as above; see `verification/audio/fish-s2-pro-2026-10-13/inventory.jsonl`.


**163 more words were added on 2026-12-21** from a corpus diff against the current MultiLanguage German quest text (all editions) and Classic entity descriptions: of 823 candidate types the dictionary did not hold, 348 survived classification as real German words or names, and those were read through in quest context (163 kept, the rest English residue or run-together scrape artifacts). In the same pass the 1,000 most frequent entries whose gloss was identical to the German word were audited: 49 corrections (mostly genitive proper names to English possessives) and 18 removals. These 163 entries have no recordings yet - clicking them plays no sound until the next recording wave; everything recorded before is unchanged.


**15,521 more words were added later on 2026-12-21** from general German vocabulary rather than quest text: the 10,000 most frequent German lemmas (noun, verb, adjective, adverb) that the dictionary did not already hold, taken from Wiktionary with their English translations and, for nouns, their plural forms from the same source. Frequency order is from the wordfreq library's German frequency data. The 1,500 most frequent of these were read through and corrected; the rest ship with the Wiktionary glosses as they stand, with part-of-speech notes. Like the earlier wave the same day, they have no recordings yet.

The reader is included in this addon, so no separate voice engine is needed.

If you have the older separate downloads, remove them: the *German Voiceover*
engine addon and the *Voiceover: Words* pack are both inside this one now, and
two packs claiming the same words is not defined.

Quest narration is a different thing and still comes in its own packs, one per
group of expansions — this covers single words only.

## German quest library

Classic Era and Forever quest texts are included in `QuestData/`, in German
and English for comparison. No separate QuestData addon is needed. With the
base addon's quest library, completed quests can be reopened to click and
learn their words; its DE/EN selector keeps vocabulary in the chosen language.

Forever has 4,267 German titles, including 3,592 quests with German descriptions
and/or objectives. Missing passages stay explicitly unavailable or labelled
as English references. The pinned Classic texts are complemented by native
Forever cache records; quest 783 uses the original version without the later
Retail Deathwing text. The original native text collected by the base addon
has priority. See `QuestData/NOTICE` for the MIT source attribution.

The dictionary loads after an installed English Quest Panel, so its old quest
chunks cannot overwrite the authoritative Classic/Forever English records.

The library's source button also opens separate MultiLanguage quest editions
and Classic item, spell and NPC references, all inside this dictionary addon.
The current client's quest edition loads; Forever does not retain the Retail
or TBC source tables. Source editions include historical and seasonal material
and may differ between DE/EN. They remain separate from game observations.
Items/spells show static source prose, and NPCs provide names and roles.
Use DE/EN and click German words in the same learning reader. See QuestData
and EntityData notices/manifests for provenance and omitted fields.

## Install

Unzip into your client's `Interface\AddOns\` and restart the game: `_retail_`,
`_classic_era_` or `_classic_beta_` (Forever). Recordings make up most of the download.

You need:

- [QuestWordHunter](https://github.com/Ironship/WordHunterWoW) **1.6.0 or newer**
- Target language set to **German**

Words stay in the pack and are not copied into your saved data. Change any translation you like — your version wins, and **Reset to dictionary** brings this one back.

## Other languages

There are packs for [French](https://github.com/Ironship/WordHunterWoW-Dictionary-FR), [Spanish](https://github.com/Ironship/WordHunterWoW-Dictionary-ES), [Italian](https://github.com/Ironship/WordHunterWoW-Dictionary-IT) and [Portuguese](https://github.com/Ironship/WordHunterWoW-Dictionary-PTBR) too. They are machine-translated; this German pack also has a large reviewed core.

Want English quest text beside the original as well? That is [English Quest Panel](https://github.com/Ironship/WordHunterWoW-ENPanel).

Retail 12.1, Classic Era and World of Warcraft: Forever. GPL v3 — see
`LICENSE`; the audio carries CC BY-NC 4.0, which `NOTICE` sets out.

## Where the audio comes from, and the one rule about it

`sounds/w/` in this repository holds the published word recordings (re-encoded to mono **16 kHz / 32 kbps OGG Vorbis** since `2.0.7` so CurseForge's packager stays under its ~1.1 GB ceiling; the original 24 kHz masters are preserved in git history at tag `v2.0.6`). The old Words repository is retained as history. The dictionary builder reads this directory directly; no audio synchronization is required. `Tools/put_voice_in_dictionary.py` in the sibling Tools repository refreshes the embedded reader and manifests, leaving word recordings untouched.

Keep unconfirmed repairs in the workspace staging folder until their text and
audio are checked. Commit approved OGG recordings together with their dictionary
updates; generator `.hash` checkpoints and verification reports are excluded
from the CurseForge runtime download.

## Rebuild (maintainers)

Blizzard API keys in `Tools/keys.env`, then:

```
python Tools/fetch_quests.py
python Tools/build_wordlist.py
python Tools/translate_google.py --workers 4 --interval 0.25
python Tools/build_dictionary_lua.py
```

Reviewed entries live in `Data/CuratedDE.jsonl` and override the machine output. Commit the generated `Data/DictionaryDE.lua`; do not commit `Data/cache/`.

For an incremental public-corpus run, `Tools/translate_incremental.py` extracts missing keys with the addon's actual Lua tokenizer. Classify names, English residue and ambiguous legacy self-glosses before running `translate --allow-network`. Publish all source/code updates first. The resumable translation cache and review queue stay outside the addon. `merge` appends accepted/revised entries after checking runtime keys; it preserves existing dictionary bytes and refuses conflicting curated replacements. New machine glosses still need contextual quality review and do not create new voice clips.

## Classic Era words

Words that only appear in Classic Era quest text are gathered separately, so a
Classic run can never write into the Retail cache:

```
python Tools/extract_classic_words.py --quests <quests.jsonl>
python Tools/translate_google.py --wordlist Data/cache/classic/wordlist_deDE.jsonl --cache Data/cache/classic/translations_de_en.jsonl
python Tools/prepare_classic_audit.py --limit 4200 --batch-size 150
# audit the batches, then:
python Tools/check_audit_effort.py --workdir Data/cache/classic/audit_work
python Tools/merge_audit.py --workdir Data/cache/classic/audit_work
python Tools/build_dictionary_lua.py
```

Everything ends up in the same `CuratedDE.jsonl` and the same
`DictionaryDE.lua`: the dictionary is keyed by word, so one file is correct for
both games.

## Licence

GPL v3 — see `LICENSE`, and `NOTICE` for the attribution the licence requires.

## Library data on demand

The download also installs small load-on-demand data modules beside the dictionary folder. Keep those folders together. Restart the game after installing this layout so WoW discovers them. Word lookup and word audio remain available immediately; quest ranges load when needed, and the full library loads in stages. Item/spell/NPC references load only when requested. The same data and lookup paths serve Retail and Forever, with their existing game and language safeguards. Loaded ranges remain in memory until the UI is reloaded. Older base addon versions retain eager library loading for compatibility.

The modules share the dictionary icon and appear under German Dictionary in the collapsible **QuestWordHunter** category of the game's addon list. Short labels such as **Retail quests (7/10)** identify each part. Keep the modules enabled; the dictionary loads them automatically. The complete dictionary and all of its modules are distributed together in one ZIP.
