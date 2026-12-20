---
document_id: CMWCS-007
document_title: "World Naming and Alias Standard"
document_type: Classification Standard
classification_system: CMWCS
schema_version: "1.0"
status: Canon framework
aliases:
  - CMWCS-007
tags:
  - CMWCS
  - NERS
  - Canon
---

# World Naming and Alias Standard

**Document ID:** CMWCS-007  
**Version:** 1.0  
**Administrative framework:** Nexus Earth Registry System (NERS)  
**Calendar standard:** New Standard Circuit (NSC)

## 1. Naming classifications

Permanent identifiers establish identity; common names support everyday recognition. Names may coexist, change or duplicate without affecting the permanent registry identity.

| Code | Name type | Description |
| --- | --- | --- |
| REG | Registry designation | Permanent alphanumeric identity |
| ABB | Abbreviated designation | Short form of registry identity |
| COM | Common name | Recognized name used throughout the Compact |
| END | Endonym | Name used by inhabitants |
| EXO | Exonym | Name assigned by external civilization |
| SCI | Scientific name | Name in scientific literature |
| HIS | Historical name | Previously recognized name |
| INF | Informal name | Colloquial name or nickname |
| LEG | Legacy designation | Original numerical registry designation |
| PRV | Provisional name | Temporary name pending recognition |

## 2. Naming origins

| Code | Origin |
| --- | --- |
| NAT | Native |
| HIS | Historical |
| GEO | Geographical |
| EVO | Evolutionary |
| BIO | Biological |
| CUL | Cultural |
| TEC | Technological |
| AST | Astronomical |
| PHE | Phenomenological |
| REF | Reference-world status |
| ADM | Administrative |
| MIX | Mixed |
| UNK | Unknown |

## 3. Naming Recognition Status (NRS)

| Code | Status |
| --- | --- |
| NRS-00 | Unnamed |
| NRS-01 | Proposed |
| NRS-02 | Provisional |
| NRS-03 | Under diplomatic or administrative review |
| NRS-04 | Officially recognized |
| NRS-05 | Widely recognized but unofficial |
| NRS-06 | Historically recognized |
| NRS-07 | Superseded |
| NRS-08 | Disputed |
| NRS-09 | Withdrawn |
| NRS-99 | Undetermined |

Here NRS-prefixed codes refer to naming recognition, while NERS is the Nexus Earth Registry System.

## 4. Naming principles and authority

Common names should be concise, recognizable, distinguishable where practical, culturally respectful, multilingual-compatible and suitable for civilian and diplomatic use. Avoid names that imply superiority, erase native identity or equate a single nation with an entire world without justification. Temporary political leadership should not determine permanent identity. No common name is mandatory.

Registry administration assigns permanent identifiers. Scientific institutions establish scientific terminology. Indigenous civilizations retain authority over their own names and endonyms. Diplomatic authorities recognize official common names, while media and the public may develop informal names. These are functional responsibilities, not a requirement to establish new independent departments.

## 5. Multilingual records

Record native name, native script, language, transliteration, translation where meaningful, phonetic representation, recognition status and naming authority. Preserve names in their native forms, including the Kareshi and Thalrathi linguistic conventions. Multiple endonyms, exonyms and informal names are permitted.

## 6. Conflicts and usage

Only registry designations are guaranteed unique. Resolve duplicate common names by appending the short designation, e.g. `Terra (TR-0142)`. Do not force civilizations to rename themselves. Administrative and operational systems use unambiguous registry identifiers, while diplomatic, news and civilian contexts may use common names. Critical routing must resolve to the verified MCDS record.

Avatar Prime can be displayed as `Avatar Prime (AV-0001)` with legacy identifier Earth-73163. The full form Earth-AV-0001 and short form AV-0001 are both valid. A conceptual Diplomatic Gate Complex display could show the common name and full designation, with Wing 17 for the established Summit assignment; gate assignments are event-specific, not identity properties.

## 7. Established names and illustrative concepts

| World | Name | Origin / status |
| --- | --- | --- |
| AV-0001 | Avatar Prime | REF; established common usage |
| AV-0002 | Reawakening | HIS; concept only |
| AV-0003 | Air Continuity | HIS; concept only |
| AV-0010 | Stillwater | ADM; concept only |
| TR-0002 | Continuity | HIS; concept only |
| TR-0006 | Orbital | TEC; concept only |
| TR-0005 | Solitary | PHE; concept only |
| AV-0008 | Ascendant | ADM; concept only |
| EV-0001 | Karesh’Thal | NAT; established world name |
| GE-0001 | Thalrath | Established world name |

The example concepts do not establish official recognition. Aotearoa is a polity on TR-0002, not automatically a name for its entire planet. Record the formal recognition status only when supported by canon.

## 8. Legacy aliases

Preserve both full and bare numeric legacy identifiers, short and full new identifiers, and appropriate common names. Historical references continue to resolve without rewriting old records. Bare numeric aliases must remain strings. A disputed or erroneous identifier is not automatically a valid alias.

```yaml
designation: Earth-AV-0001
short_designation: AV-0001
legacy_designation: Earth-73163
common_name: Avatar Prime
common_name_origin: REF
name_recognition_status: NRS-99
names:
  endonyms: []
  exonyms: []
  scientific_names: []
  historical_names: []
  informal_names: []
  provisional_names: []
linguistic_records: []
aliases:
  - Earth-AV-0001
  - AV-0001
  - Earth-73163
  - "73163"
  - Avatar Prime
```

The example intentionally leaves formal recognition and endonyms unverified rather than assuming an official act of recognition.

## Related standards

- [[CMWCS-001 - Master Classification System]]
- [[CMWCS-004 - Permanent World Designations]]
- [[CMWCS-008 - Legacy Conversion Registry]]
- [[CMWCS-009 - Registry Administration]]
