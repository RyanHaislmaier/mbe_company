# Meeting Notes Directory

This directory contains structured meeting notes for the Epitaxial Oxide Platform startup development.

## File Naming Convention
`YYYY-MM-DD_<participant>_<topic>.json`

Example: `2025-12-01_roman_meeting.json`

## JSON Structure

Each meeting note file follows this structure:

```json
{
  "meeting_id": "YYYY-MM-DD-NNN",
  "date": "YYYY-MM-DD",
  "attendees": ["Person1", "Person2"],
  "location": "Virtual/In-person/Location",
  "duration_minutes": null,
  "summary": "Brief summary of meeting",

  "key_updates": { ... },
  "business_development": { ... },
  "insider_market_intelligence": { ... },
  "team_capabilities_to_leverage": { ... },
  "strategic_roadmap": { ... },

  "action_items": [
    {
      "owner": "Name",
      "task": "Description",
      "priority": "HIGH/MEDIUM/LOW",
      "status": "PENDING/IN_PROGRESS/COMPLETED",
      "deadline": "YYYY-MM-DD or null"
    }
  ],

  "next_meeting": "YYYY-MM-DD or null",
  "notes_author": "Name",
  "last_updated": "YYYY-MM-DD"
}
```

## Meeting Index

| Date | File | Key Topics |
|------|------|------------|
| 2025-12-01 | `2025-12-01_roman_meeting.json` | Komponenten 300mm confirmed, PDI pathway, customer discovery priority |

## Usage

These notes are designed to be:
1. **Machine-readable** for AI-assisted research and document generation
2. **Searchable** by topic, action item, or participant
3. **Versionable** with `last_updated` timestamps
4. **Actionable** with clear owner assignments and priorities

## Key Insights Tracker

### Confirmed Intelligence (HIGH VALUE)
- [x] Komponenten has 300mm capability (sold system to undisclosed non-Chinese company)
- [x] NVIDIA seeking BTO substrates via GlobalFoundries/PsiQuantum for optical transceivers
- [x] Kepler Computing purchased STO wafers at $25K/wafer (10 wafer order)

### Pending Research
- [ ] Full customer discovery (silicon photonics, quantum computing, ferroelectrics)
- [ ] EXIST funding program details
- [ ] Humboldt Innovation Funding details
- [ ] Kepler Computing use case analysis
