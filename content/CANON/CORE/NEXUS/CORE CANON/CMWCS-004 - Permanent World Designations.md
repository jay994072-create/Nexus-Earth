---
document_id: CMWCS-004
document_title: "Permanent World Designation Standard"
document_type: Classification Standard
classification_system: CMWCS
schema_version: "1.0"
status: Canon framework
aliases:
  - CMWCS-004
tags:
  - CMWCS
  - NERS
  - Canon
---

# Permanent World Designation Standard

**Document ID:** CMWCS-004  
**Version:** 1.0  
**Administrative framework:** Nexus Earth Registry System (NERS)  
**Calendar standard:** New Standard Circuit (NSC)

## 1. Designation format

`Earth-XX-####`

| Component | Specification | Purpose |
| --- | --- | --- |
| Earth | Literal prefix | Identifies a registered Earth variant |
| XX | Two uppercase letters A–Z | Original registry family series |
| #### | Four decimal digits, 0001–9999 | Permanent serial within that series |

Full form: `Earth-AV-0001`. Abbreviated form: `AV-0001`. The short form resolves to the same identity. Preserve leading zeroes as text. The registry number does not encode discovery chronology, divergence, political status, population, priority or technological capability. `0000` is reserved for administrative/system usage and is not assigned to an Earth.

## 2. Allocation and capacity

Each family maintains its own serial series. Reference worlds preferably receive 0001 during initial conversion, without implying superiority or discovery chronology. Subsequent numbers are issued from the unused series under authoritative registry control. No retired, archived or duplicate identifier may be reassigned to another Earth. The initial six series provide 59,994 identifiers; 676 potential series provide 6,759,324 identifiers. If exhausted, an extended numeric format may be introduced without altering issued identifiers; no extended format is yet specified.

## 3. Permanent identity versus current classification

The original registry family remains embedded in the designation forever. A world initially registered under EV and scientifically reclassified to a newly established KA family retains its EV designation; its `world_family` changes to KA. The same rule applies to UN registrations. Reference status and divergence scores are separate, revisable metadata.

## 4. Legacy compatibility

All previous valid numeric designations remain searchable aliases. Historical documents retain their original identifiers. Common names can change, coexist or duplicate; they do not substitute for the unique registry identifier in critical operations. MCDS coordinates and dimensional identity records are maintained separately.

## 5. Registration integrity

Permanent allocation requires verified dimensional identity, duplicate checking and an authoritative registry record. The complete workflow and duplicate-resolution rules are defined in CMWCS-009. A duplicate registration retired after verification resolves to the surviving authoritative record; the retired code is not reused.

## 6. Minimal identity metadata example

```yaml
designation: Earth-AV-0001
short_designation: AV-0001
legacy_designation: Earth-73163
registry_family: AV
world_family: AV
registry_number: "0001"
common_name: Avatar Prime
aliases:
  - Earth-73163
  - "73163"
  - Earth-AV-0001
  - AV-0001
  - Avatar Prime
```

The flat form is useful for Obsidian indexing; CMWCS-009 supplies a comprehensive nested template. If both are maintained, use one authoritative value and keep any indexed mirror synchronized.

## Related standards

- [[CMWCS-001 - Master Classification System]]
- [[CMWCS-002 - World Family Classification]]
- [[CMWCS-007 - World Naming and Aliases]]
- [[CMWCS-008 - Legacy Conversion Registry]]
- [[CMWCS-009 - Registry Administration]]
