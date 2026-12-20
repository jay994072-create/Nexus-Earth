---
document_id: CMWCS-003
document_title: "Divergence Classification Standard"
document_type: Classification Standard
classification_system: CMWCS
schema_version: "1.0"
status: Canon framework
aliases:
  - CMWCS-003
tags:
  - CMWCS
  - NERS
  - Canon
---

# Divergence Classification Standard

**Document ID:** CMWCS-003  
**Version:** 1.0  
**Administrative framework:** Nexus Earth Registry System (NERS)  
**Calendar standard:** New Standard Circuit (NSC)

## 1. Primary Divergence Index (PDI)

PDI expresses the overall degree of difference from a designated family reference Earth. It does not establish superiority, legitimacy, technological sophistication or the actual direction of historical branching. A reference is a comparison baseline, not an original reality.

| Index | Classification | Description |
| --- | --- | --- |
| 00 | Reference | Designated reference Earth. |
| 01 | Minimal | Minor historical or localized differences. |
| 02 | Slight | Recognizable history with regional deviations. |
| 03 | Moderate | Significant national or cultural differences. |
| 04 | Substantial | Major geopolitical and historical differences. |
| 05 | Major | Substantially different global historical development. |
| 06 | Extensive | Fundamentally different civilizational development. |
| 07 | Profound | Major biological, geological or environmental differences within the family. |
| 08 | Extreme | Radical departures from the family reference. |
| 09 | Exceptional | Near the recognized boundaries of the family. |
| 99 | Undetermined | Insufficient information or no established reference. |

## 2. Secondary Divergence Indices

Each dimension uses the common 00–09 magnitude scale (00 = no established difference for that dimension; 99 = undetermined). Discipline-specific benchmarks must reflect the named comparison reference.

| Code | Dimension | Scope |
| --- | --- | --- |
| GEO | Geographical | Continents, landforms and surface configuration |
| GLG | Geological | Planetary geology and geologic history |
| EVO | Evolutionary | Evolutionary lineages and deep biological history |
| BIO | Biological | Species, physiology and biological traits |
| ENV | Environmental | Climate, ecosystems and environmental conditions |
| HIS | Historical | Historical events and their consequences |
| CIV | Civilizational | Institutions, cultures and civilization development |
| TEC | Technological | Difference in technological development, not an absolute capability score |
| PHY | Physical | Physical laws and phenomena |
| COS | Cosmological | Astronomical and cosmological context |

## 3. Assessment rules

Record the reference world/profile, scope, evidence, assessment date, responsible authority and verification level. Reassess indices as knowledge changes without changing permanent registry identity. Unknown differences are not scored zero. Cross-family comparison may be documented explicitly but is not substituted silently for the ordinary family-relative assessment.

The framework does not establish a numerical weighting or automatic formula for PDI. It is an evidence-based synthesis, and quantitative domain thresholds and weighting remain to be developed by the appropriate scientific authority. Do not average unknown values or assume equal weights.

## 4. Illustrative profile — Earth-TR-0002 (legacy Earth-63143)

The previously discussed illustrative scores were GEO 00, GLG 00, EVO 01, BIO 02, ENV 02, HIS 06, CIV 05, TEC 03, PHY 00, COS 00, and an example PDI of 05. These are demonstrations only and are not verified ratings against the subsequently selected TR reference. Reassess before entry into the planetary registry.

```yaml
divergence:
  reference_world:
  reference_world_status: false
  primary_index: "99"
  secondary_indices:
    geographical: "99"
    geological: "99"
    evolutionary: "99"
    biological: "99"
    environmental: "99"
    historical: "99"
    civilizational: "99"
    technological: "99"
    physical: "99"
    cosmological: "99"
```

## Related standards

- [[CMWCS-001 - Master Classification System]]
- [[CMWCS-002 - World Family Classification]]
- [[CMWCS-005 - Secondary World Attributes]]
- [[CMWCS-006 - Technological Classification]]
- [[CMWCS-009 - Registry Administration]]
