---
document_id: DOC-002
document_title: Metadata Property Registry
classification: Documentation Standard
canon_status: LOCKED
tier: 1
tags:
  - metadata
  - yaml
  - standards
fields:
  - name: canon_status
    type: Input
    options: {}
    path: ""
    id: NIBZKs
version: "2.1"
limit: 20
mapWithTag: false
icon: package
tagNames:
filesPaths:
bookmarksGroups:
excludes:
extends:
savedViews: []
favoriteView:
fieldsOrder:
  - NIBZKs
---
# DOC-002 — Metadata Property Registry

## Overview

This document defines every approved YAML property used throughout the Nexus Earth archive.

Only registered property names should be used in canon documents.

---

# Universal Properties

| Property | Type | Description |
|----------|------|-------------|
| type | Text | Primary document type |
| canon_status | Text | Canon status |
| record_status | Text | Record lifecycle |
| tags | List | Metadata tags |
| created | Date | Creation date |
| updated | Date | Last update |

---

# Identification

| Property | Type | Description |
|----------|------|-------------|
| character_id | Text | Character identifier |
| organization_id | Text | Organization identifier |
| location_id | Text | Location identifier |
| technology_id | Text | Technology identifier |
| vehicle_class_id | Text | Vehicle class identifier |
| mission_id | Text | Mission identifier |
| scene_id | Text | Scene identifier |
| event_id | Text | Event identifier |
| species_id | Text | Species identifier |
| language_id | Text | Language identifier |
| policy_id | Text | Policy identifier |
| charter_id | Text | Charter identifier |
| document_id | Text | Standards/reference document identifier |

---

# General Metadata

| Property              | Type |
| --------------------- | ---- |
| title                 | Text |
| short_title           | Text |
| earth                 | Text |
| world                 | Text |
| era                   | Text |
| classification        | Text |
| status                | Text |
| appears_in            | List |
| related_events        | List |
| related_locations     | List |
| related_organizations | List |
| related_technologies  | List |

---

# Character Properties

| Property | Type |
|----------|------|
| role | Text |
| occupation | Text |
| affiliation | List |
| age | Number |
| birthplace | Text |
| nationality | Text |

---

# Organization Properties

| Property | Type |
|----------|------|
| headquarters | Text |
| jurisdiction | Text |
| parent_organization | Text |
| leadership | List |

---

# Technology Properties

| Property | Type |
|----------|------|
| technology_type | Text |
| technology_origin | Text |
| manufacturer | Text |
| operator | Text |
| readiness_level | Text |
| security_classification | Text |
| safety_classification | Text |
| lifecycle_stage | Text |

---

# Species Properties

| Property | Type |
|----------|------|
| body_plan | Text |
| body_covering | Text |
| locomotion | Text |
| reproduction | Text |
| diet | Text |

---

# Mission Properties

| Property | Type |
|----------|------|
| mission_type | Text |
| priority | Text |
| objective | Text |
| mission_outcome | Text |
| date_time_group | Text |

---

# Location Properties

| Property | Type |
|----------|------|
| location_type | Text |
| population | Number |
| area | Text |
| elevation | Text |
| coordinates | Text |

---

End of Standard