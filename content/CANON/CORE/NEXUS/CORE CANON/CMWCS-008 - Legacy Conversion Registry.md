---
document_id: CMWCS-008
document_title: "Legacy Designation Conversion Registry"
document_type: Classification Standard
classification_system: CMWCS
schema_version: "1.0"
status: Canon framework
aliases:
  - CMWCS-008
tags:
  - CMWCS
  - NERS
  - Canon
---

# Legacy Designation Conversion Registry

**Document ID:** CMWCS-008  
**Version:** 1.0  
**Administrative framework:** Nexus Earth Registry System (NERS)  
**Calendar standard:** New Standard Circuit (NSC)

## 1. Conversion policy

Preserve all validated legacy identifiers, underlying dimensional coordinates, historical classifications and existing document IDs. Assign unique permanent identities according to CMWCS-004. Registry numbers are not discovery order or a ranking. Resolve conflicts before permanent assignment. The table below is the approved working migration crosswalk from Phase VII; it does not claim that existing Earth files have already been modified.

## 2. Master conversion registry

| New full designation | Short form | Legacy designation | Identifying characteristics |
| --- | --- | --- | --- |
| Earth-TR-0001 | TR-0001 | Earth-63147 | Traditional reference; Korra “Seawolf” Waters |
| Earth-TR-0002 | TR-0002 | Earth-63143 | Indigenous geopolitical continuity; Aotearoa |
| Earth-TR-0003 | TR-0003 | Earth-63156 | Petrov-Sato family |
| Earth-TR-0004 | TR-0004 | Earth-63180 | Team Warrior; Girty-Li family |
| Earth-TR-0005 | TR-0005 | Earth-63083 | Caelion-only connectivity |
| Earth-TR-0006 | TR-0006 | Earth-61573 | Orbital colonies; Pix Juno |
| Earth-TR-0007 | TR-0007 | Earth-62417 | Korra Ashouwak |
| Earth-AV-0001 | AV-0001 | Earth-73163 | Avatar Prime; reference Earth |
| Earth-AV-0002 | AV-0002 | Earth-73160 | Bending reawakening |
| Earth-AV-0003 | AV-0003 | Earth-73161 | Air Nomad continuity |
| Earth-AV-0004 | AV-0004 | Earth-73165 | Avatar Asami Sato |
| Earth-AV-0005 | AV-0005 | Earth-73167 | Modern bending civilization |
| Earth-AV-0006 | AV-0006 | Earth-73169 | Avatar Korra Sato; Master P’Li |
| Earth-AV-0007 | AV-0007 | Earth-73171 | Modern bending civilization |
| Earth-AV-0008 | AV-0008 | Earth-73187 | Avatar Korra Kunuk; advanced technology |
| Earth-AV-0009 | AV-0009 | Earth-73251 | Modern bending civilization |
| Earth-AV-0010 | AV-0010 | Earth-73147 | Nonbending Avatar geography; Petrov-Sato family |
| Earth-EV-0001 | EV-0001 | Earth-88412 | Karesh’Thal; Rakan, Vekari and Thalen |
| Earth-GE-0001 | GE-0001 | Earth-31753 | Thalrath; Thalrathi civilization |

The two similar legacy identifiers **Earth-63147** (TR-0001) and **Earth-73147** (AV-0010) are distinct worlds. TR-0001 is the Traditional family reference; AV-0001 is Avatar Prime. GE-0001 is classified primarily by its distinctive geography, while the Thalrathi biological characteristics belong in its secondary profile. The initial EV and GE assignments do not require a new KA or TH family code.

### Allocation summary

| Family | Assigned | Next unused serial in initial crosswalk |
| --- | --- | --- |
| TR | 7 | 0008 |
| AV | 10 | 0011 |
| EV | 1 | 0002 |
| GE | 1 | 0002 |
| EX | 0 | 0001 |
| UN | 0 | 0001 |

There are 19 working assignments and six pending legacy records (25 identified records in this initial review). This is not the entire Compact registry. The next serials above are planning values, subject to checking the full registry before allocation.

## 3. Pending planetary records

| Legacy designation | Known information from earlier review | Candidate family |
| --- | --- | --- |
| Earth-39675 | Established member; incomplete profile | Undetermined |
| Earth-41375 | Undeveloped planetary record | Undetermined |
| Earth-41734 | Jax; engineering and industrial culture | Undetermined |
| Earth-41753 | Councilor Ajaia Sa; Sakaran culture; Sa’kari | TR or GE |
| Earth-57466 | Councilor Buhan Long; advanced industry | TR (provisional) |
| Earth-62351 | Councilor Ky Lo; Kunlun Zhen; Kunlha language | TR (provisional) |

Do not assign serials or permanent UN designations merely because the author-side profiles are incomplete. Confirm geography, planetary lineage and other defining characteristics first.

## 4. Legacy scientific classifications

Retain Class I through Class V as historical classifications. A validated mapping to the new family system has not yet been established. For Karesh’Thal, preserve the legacy Class V designation and its historical significance alongside EV-0001.

```yaml
designation: Earth-EV-0001
legacy_designation: Earth-88412
legacy_classification: Class V
registry_family: EV
world_family: EV
common_name: "Karesh’Thal"
```

## 5. Canon document identifiers

Do not bulk replace established document IDs. New files may adopt the new convention, while migrated files retain their existing identifiers and may add the new form as an alias after checking uniqueness.

| Illustrative existing document ID | Possible future form or alias |
| --- | --- |
| FAM-63143-001 | FAM-TR-0002-001 |
| CHAR-62417-001 | CHAR-TR-0007-001 |
| HIS-73160-001 | HIS-AV-0002-001 |
| SPEC-88412-001 | SPEC-EV-0001-001 |
| GOV-31753-001 | GOV-GE-0001-001 |
| AVA-73187-004 | AVA-AV-0008-004 |

These document IDs are examples, not a validated inventory. A migrated character record could retain its original document ID and update its world-of-origin property, with the old world reference retained separately.

```yaml
document_id: CHAR-62417-001
document_title: Korra Ashouwak
earth: Earth-TR-0007
legacy_earth: Earth-62417
aliases:
  - CHAR-TR-0007-001
```

## 6. Source verification and suspected inconsistencies

The following were reported in the earlier Phase VII review and are migration audit leads only; the underlying source records have not been independently reverified during this compilation. Do not automatically correct, alias or register these strings without checking their source context.

| Record | Reported discrepancy |
| --- | --- |
| Summit Attending Worlds Registry | Earth-63413 where Earth-63143 may be intended |
| Earth-63147 Delegation Roster | Earth-63417 in metadata |
| Earth-63083 World Profile | Filename reportedly contains NERS-63803-001 |
| Thalrath World Profile | Frontmatter reportedly references Earth-73187 and Earth-73171 |
| Undeveloped Earth profiles | Frontmatter reportedly copied from Earth-73187 |

## 7. Obsidian migration checklist (editorial implementation)

- [ ] Back up the existing vault.
- [ ] Verify the master crosswalk against primary world records.
- [ ] Reconcile suspected copied metadata and conflicting legacy IDs.
- [ ] Install the nine CMWCS Markdown standards.
- [ ] Update primary Earth profiles and preserve legacy aliases.
- [ ] Update character Earth-of-origin properties.
- [ ] Update government, organization and location records.
- [ ] Update transportation and diplomatic registries.
- [ ] Verify backlinks, cross-references and unique alias resolution.
- [ ] Use the new designation convention for future records.
- [ ] Preserve historical document IDs and original dialogue.
- [ ] Perform a final registry integrity audit.

This is an author-side checklist, not an in-universe administrative event or a record of completed edits. No implementation date has been assigned.

## Related standards

- [[CMWCS-001 - Master Classification System]]
- [[CMWCS-002 - World Family Classification]]
- [[CMWCS-004 - Permanent World Designations]]
- [[CMWCS-007 - World Naming and Aliases]]
- [[CMWCS-009 - Registry Administration]]
