---
document_id: CORE-002B
document_title: Official Date Formats & Timestamp Standards
world: Nexus Earth-Asteros-Caelion-Thalor
canon_status: Canon
tier: 0
---

# Overview

This document establishes the official date and timestamp formatting standards used throughout the Nexus Earth Compact.

All government agencies, member world delegations, scientific organizations, military commands, transportation authorities, engineering projects, and historical archives shall use these standards unless a more specialized format has been formally adopted.

These standards ensure consistency across all official Compact records regardless of language or originating member world.

---

# Chronological Eras

All official records utilize the:

**Nexus Standard Calendar (NSC)**

Years are expressed using the **era following ratification of the Nexus Earth Compact Charter.

Historical documents prior to the Charter use the **After Discovery (AD)** era.

Examples:

517 NSC

42 AD

---

# Standard Written Date

The standard written format is:

Day Interval Year

Examples:

17 Bloomtide 517 NSC

3 Founding 125 AD

21 Deepnight 403 NSC

This format is used for:

- Government correspondence
- Diplomatic communications
- Public records
- Civil documentation
- Historical publications

---

# Official Numeric Date

Numeric format:

YYYY-III-PP-CC

Where:

- YYYY = NSC
- III = Interval (01–17)
- PP = Pentad (01–05)
- CC = Cycle (01–05)

Example:

517-03-02-04

Meaning:

Year 517

Interval 3

Pentad 2

Cycle 4

This format is preferred for:

- Databases
- Computer systems
- Engineering documentation
- Scientific records

---

# Official Timestamp

The complete timestamp format is:

YYYY-III-PP-CC HH:MM:SS

Example:

517-03-02-04 14:37:52

where:

HH = Mark (00–25)

MM = Unit (00–59)

SS = Segment (00–59)

---

# Time Zone Designators

Official suffixes include:

LCT — Local Capital Time

OST — Orbital Standard Time

Examples:

517-03-02-04 14:37:52 LCT

517-03-02-04 18:12:09 OST

---

# Historical Dates

Dates before Charter Ratification shall use the After Discovery era.

Examples:

12 Firstlight 38 AD

96-12-03-01 AD

Historical documents shall never be converted into NSC unless specifically discussing chronology.

---

# Archival Citation Format

Archive references should include:

Document ID

Revision (if applicable)

Date

Example:

CORE-002 Revision 1.0

17 Bloomtide 517 NSC 

---

# Engineering & Scientific Records

Engineering documentation shall utilize the numeric timestamp format.

Example:

Timestamp:

517-08-04-02 21:14:08 OST

This ensures chronological sorting across all digital systems.

---

# Military & Security Records

Operational reports may omit written interval names in favor of numeric notation.

Example:

517-14-05-01

This minimizes ambiguity during operations.

>Date-Time Group (DTG) — The standardized numeric representation of an official Nexus Standard Calendar date and time used for operational, engineering, security, military, emergency management, transportation, and scientific communications.

Date only: 511-06-03-01

Date and Time: 511-06-03-01 08:14:37

Full operational DTG: 511-06-03-01 08:14:37 LCT




---

# File Metadata Recommendations

Archive metadata should include:

```yaml
calendar: NSC
year: 517
interval: 3
pentad: 2
cycle: 4
time_zone: LCT
```

---

# Internationalization

Individual member civilizations may continue to use local calendars, cultural holidays, and traditional date systems for domestic purposes.

Official Compact records shall always include an NSC equivalent.

---

# Chronological Ordering

When sorting records, the following hierarchy shall be used:

Year

Interval

Pentad

Cycle

Mark

Unit

Segment

This guarantees chronological ordering across all Compact archives.

---

>ISO Equivalency
The numeric timestamp format serves the same role within the Nexus Earth Compact that ISO 8601 serves on modern Earth, providing an unambiguous and machine-readable standard for all official records.



# Authority

This document supplements:

[[CORE-002 — Calendar and Time Calculations]]

[[CORE-002A — Nexus Standard Calendar Nomenclature]]

---

End of File

Canon Status: CANON