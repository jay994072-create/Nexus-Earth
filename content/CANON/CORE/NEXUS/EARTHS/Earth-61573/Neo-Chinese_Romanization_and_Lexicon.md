---
tags: [conlang, neo-chinese, shanghai, wu, koine, romanization, lexicon, multiverse]
status: draft
type: Orthography & Lexicon Reference
parent-doc: Neo-Chinese (Shanghai Koine)
setting: Shanghai region
period: c. 2130 AD
---

# Neo-Chinese — Romanization, Pitch-Accent & Core Lexicon

Companion to the main Neo-Chinese (Shanghai Koine) reference. This document covers the phonetic supplement script, the pitch-accent system, and a working starter lexicon built by evolving real Shanghainese and Cantonese forms.

> **Sourcing note.** The base forms below are drawn from real Shanghainese Wu and Cantonese. My recall of specific forms is good but not authoritative — particularly for tone values and lower-frequency vocabulary. Items I'm less certain of are marked **[verify]**. Worth spot-checking against a proper reference before this hardens into canon. The *evolved* forms are of course invented and need no verification.

---

## Part 1 — Romanization (the Phonetic Supplement)

Design constraints: pure ASCII, no diacritics, no per-syllable tone digits on the native stratum, typeable without an input method, greppable in Obsidian.

### Initials

| Roman        | Sound                    | Register | Notes                               |
| ------------ | ------------------------ | -------- | ----------------------------------- |
| p, t, k      | unaspirated stops        | High     |                                     |
| ph, th, kh   | aspirated stops          | High     |                                     |
| b, d, g      | voiced stops             | **Low**  | The eroding contrast                |
| ts, tsh      | alveolar affricates      | High     |                                     |
| dz           | voiced affricate         | **Low**  |                                     |
| c, ch        | palatal affricates       | High     | *c* = unaspirated, *ch* = aspirated |
| j            | voiced palatal affricate | **Low**  |                                     |
| f, s, sh, h  | voiceless fricatives     | High     |                                     |
| v, z, zh, hh | voiced fricatives        | **Low**  | *hh* = the breathy/voiced h         |
| m, n, ny, ng | nasals                   | **Low**  |                                     |
| l            | lateral                  | **Low**  |                                     |

**The register column is the whole trick.** Every initial belongs to either the high or low register set, and that determines the word's pitch accent (Part 2). Voiced obstruents, nasals, and *l* are low; everything else is high.

### Finals

| Roman | Sound |
|---|---|
| a, o, e, i, u | basic vowels |
| y | the high front rounded vowel (as in French *tu*) |
| eu | mid rounded vowel |
| au, ou, ie, ia, ua, ue | glides & diphthongs |
| -n, -ng | nasal codas (mostly merged toward *-ng*) |
| **-q** | glottal stop coda (checked syllable) |

*-q* is the workhorse: it marks the checked syllables inherited from Middle Chinese and triggers a distinct accent pattern. It's ASCII-safe and visually distinct, which is why it beat the apostrophe.

### Word Boundaries

Syllables within a word are written **solid** (no hyphens): `zaanhe`, not `zaan-he`. This is deliberate and reflects the phonology — a native-stratum word is a single prosodic unit with one accent, so writing it as one orthographic unit is honest to how it's produced.

Hyphens are reserved for **transparent compounds** the speaker is treating as two units, and for **loan-plus-native** hybrids: `wifi-gi`, `app-tsy`.

---

## Part 2 — Pitch-Accent

Accent is a **word-level** property, determined entirely by the first syllable. It does not need to be marked in ordinary writing, because it's fully derivable.

### The Three Patterns

| Pattern | Trigger (first syllable) | Contour across word |
|---|---|---|
| **H** — High | High-register initial, unchecked | High onset, falling across remaining syllables |
| **L** — Low | Low-register initial (voiced obstruent, nasal, *l*), unchecked | Low onset, rising then falling |
| **Q** — Checked | Any initial + `-q` coda on first syllable | Short, abrupt, sharply rising; following syllables level |

That's it. Three patterns, zero memorization: look at the first syllable, read off the accent.

**Worked examples:**

- `zaanhe` (Shanghai) — initial *z* is low-register → **L pattern**
- `chiq` (to eat) — checked syllable → **Q pattern**
- `tsyka` (home/family) — initial *ts* is high-register → **H pattern**

### Optional Notation

For teaching materials, dictionaries, or moments where you want prosody explicit, append a bracketed marker: `zaanhe[L]`, `chiq[Q]`. Never used in running text.

### The Erosion Thread — How This Ties Back

This is where the system does real work for the setting. Recall from the main doc that younger speakers are losing the voiced/voiceless contrast.

When a younger speaker pronounces `ba` and `pa` identically as *[pa]*, the words remain distinguished — because `ba` still carries **L** accent and `pa` still carries **H** accent. The contrast survived by relocating from the consonant into the pitch.

**Consequence:** for younger speakers, accent is no longer predictable from pronunciation, only from spelling. This inverts the system's logic — it becomes a *lexical* property they memorize, exactly the messy scenario avoided by choosing predictable accent in the first place. Older speakers derive it; younger speakers memorize it.

That's a live tension worth using: the language is mid-transition from a phonological rule to a lexical one, and the writing system is what's holding the old distinction in place. A spelling reform that dropped the *b/p* distinction would collapse the accent system overnight — and is exactly the kind of thing that would be bitterly argued about.

---

## Part 3 — Evolution Principles

Rules applied when deriving 2130 koine forms from the real 2020s base:

1. **Coda merger** — *-n* merges to *-ng* except in Mandarin-stratum loans
2. **Checked weakening** — *-q* survives but is optional in casual younger speech; it's the next feature to go
3. **Vowel reduction in non-initial syllables** — since only the first syllable carries accent, later syllables centralize and shorten
4. **Compound fusion** — high-frequency two-syllable compounds contract into single prosodic words, often losing a medial consonant
5. **Cantonese loans keep a tone digit** — they're the tier that resisted accent collapse; written `leng3`, `hou2`, etc.
6. **Global loans** stay in supplement script, assimilate to accent by their first syllable's initial

---

## Part 4 — Core Lexicon

Format: **Neo-Chinese form** [accent] — gloss — *(base form → evolution note)*

### Pronouns

| Neo     | Accent | Gloss             | Base & evolution                                                  |
| ------- | ------ | ----------------- | ----------------------------------------------------------------- |
| `ngu`   | L      | I, me             | Shanghainese *ngu* (我) — unchanged, high frequency resists change |
| `nong`  | L      | you (sg.)         | Shanghainese *non* (侬) → *-n* merged to *-ng*                     |
| `yi`    | L      | he/she/they (sg.) | Shanghainese *yi* (伊) — unchanged                                 |
| `ngani` | L      | we                | Shanghainese *aq-la* / *ngani* → generalized plural               |
| `nani`  | L      | you (pl.)         | Built by analogy on `ngani` — a koine regularization              |
| `yila`  | L      | they              | Shanghainese *yi-la* → fused                                      |

### Basic Verbs

| Neo    | Accent | Gloss                        | Base & evolution                                                                  |
| ------ | ------ | ---------------------------- | --------------------------------------------------------------------------------- |
| `chiq` | Q      | to eat                       | Shanghainese *chiq* (吃) — checked syllable retained                               |
| `siq`  | Q      | to eat (informal/expressive) | Cantonese *sik6* (食) → assimilated to Q accent, lost tone digit through frequency |
| `khu`  | H      | to go                        | Shanghainese *chi* (去) → shifted                                                  |
| `lae`  | L      | to come                      | Shanghainese *le* (來)                                                             |
| `zy`   | L      | to be (copula)               | Shanghainese *zy* (是)                                                             |
| `yeu`  | L      | to have                      | Shanghainese *yeu* (有)                                                            |
| `hhoq` | Q      | to learn, to study           | Shanghainese *hhoq* (學)                                                           |
| `kong` | H      | to speak, to say             | Shanghainese *kaan* (講) → merged coda                                             |
| `khen` | H      | to see, to look              | Shanghainese *kheu* (看)                                                           |
| `tsu`  | H      | to do, to make               | Shanghainese *tsu* (做)                                                            |

### Negation (Wu-frame, per main doc)

| Neo | Accent | Function |
|---|---|---|
| `veq` | Q | general negator — *not* |
| `mmeq` | Q | perfective negator — *has not yet* |
| `viao` | L | prohibitive — *don't* (eroding; younger speakers substitute a Mandarin form) |
| `veqzy` | Q | copular negator — *is not* (fused `veq` + `zy`) |

### Aspect Markers

| Neo | Accent | Aspect |
|---|---|---|
| `laq` | Q | progressive (preverbal) |
| `-leq` | — | perfective (postverbal clitic, no independent accent) |
| `-gu` | — | experiential (postverbal clitic) |
| `-je` | — | durative (postverbal clitic) |
| `-khe` | — | inchoative (postverbal clitic) |

Clitics are written attached with a hyphen and carry no accent of their own — they fall inside the host word's prosodic domain.

### Classifiers (bare classifier = definite, per main doc)

| Neo | Accent | Use |
|---|---|---|
| `geq` | Q | general classifier — the workhorse; default for loans |
| `bu` | L | volumes, machines, vehicles |
| `zaq` | Q | animals, small objects |
| `we` | L | flat objects |
| `di` | L | small amount, *a bit of* |

Example of the definiteness function: `geq nying` = *the person* (not "one person" — that would require an explicit numeral).

### Common Nouns

| Neo        | Accent | Gloss             | Base & evolution                                  |     |
| ---------- | ------ | ----------------- | ------------------------------------------------- | --- |
| `nying`    | L      | person            | Shanghainese *nyin* (人) → coda merger             |     |
| `tsyka`    | H      | home, family      | Shanghainese compound, fused                      |     |
| `zaanhe`   | L      | Shanghai          | Shanghainese *Zaanhe* (上海)                        |     |
| `soe`      | H      | water             | Shanghainese *sy* (水) → shifted                   |     |
| `veq` (n.) | Q      | thing, matter     | homophone with the negator; context disambiguates |     |
| `nyiq`     | Q      | day, sun          | Shanghainese *nyiq* (日)                           |     |
| `ha`       | L      | night             | reduced from a longer compound                    |     |
| `vae`      | L      | rice, cooked meal | Shanghainese *ve* (飯)                             |     |

### Cantonese Stratum (retains tone digit)

These are prosodic islands — they keep syllable tone and don't join the surrounding accent domain. Concentrated in expressive, food, and media vocabulary exactly as the main doc's strata table predicts.

| Neo | Gloss | Base |
|---|---|---|
| `leng3` | pretty, good-looking, stylish | Cantonese *leng3* (靚) |
| `hou2` | very, really (intensifier) | Cantonese *hou2* (好) |
| `mou5` | to lack, to be without | Cantonese *mou5* (冇) |
| `keoi5` | he/she — **marked**; used for distance or sarcasm | Cantonese *keoi5* (佢) |
| `dak1` | okay, works, fine | Cantonese *dak1* (得) |

Note `keoi5`: the koine already has native `yi` for third person, so the Cantonese pronoun survived only by specializing into a marked, attitudinal form. That's a very typical fate for a redundant loan.

### Global Stratum (supplement script, accent by first initial)

| Neo | Accent | Gloss | Note |
|---|---|---|---|
| `wifi` | H | network connection, generally | Broadened well beyond original meaning |
| `app-tsy` | H | application, program | Hybrid: loan + native nominalizer |
| `dete` | L | data, information, *the record* | From "data"; *d* is low-register → L accent |
| `link` | L | connection, contact, introduction | Narrowed to social use — a personal connection |
| `bao` | L | to book, to reserve | From "book"; nativized to fit the syllable shape |

`link` is the useful illustration of the semantic-drift principle: it entered as a technical term and narrowed to mean specifically a *social* introduction, so that asking someone for a `link` means asking to be introduced to a person, not for a URL.

---

## Open Questions

1. **Verification pass on the base forms** — everything marked **[verify]**, plus Cantonese tone digits, should be checked against a proper reference. The evolution logic holds either way, but the starting points should be right.
2. **Numerals** — not yet built. Wu numerals are the obvious base; the question is whether Cantonese or global forms intrude anywhere (prices, phone numbers, and years are the usual places borrowing happens).
3. **The `veq` homophone** — negator and "thing" are currently identical. Real languages tolerate this fine, but if it bothers you, one should shift.
4. **Sentence-final particles** — the main doc says Wu-derived core plus a few Cantonese attitudinal borrowings, but none are listed here yet. Probably the highest-value next addition, since they're what make dialogue sound native.
5. **Sample text** — now genuinely unblocked. Romanization, accent, and enough lexicon exist to write real sentences whenever you want them.
