---
name: offender-check
description: Check the sex offender registry near a US address, search a name, save places for move-in alerts, and review recent changes with OffendersNearMe, safely. Use when someone asks who is on the sex offender registry near a home, school, rental they're moving into, park or other place, or wants alerts when that changes.
---

# Checking the sex offender registry with OffendersNearMe

OffendersNearMe answers from official state sex offender registries. Its tools come from the `offendersnearme` MCP server:

| Tool                        | Who         | What                                                                                                       |
| --------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------- |
| `check_address`             | everyone    | Counts within ¼, ½ and 1 mile, the nearest record in full, the rest locked (every record for subscribers). |
| `search_name`               | subscribers | One state's registry by name.                                                                              |
| `get_record`                | everyone    | One record by id: full for subscribers and Mississippi records.                                            |
| `list_places`, `save_place` | subscribers | Up to 5 saved places with move-in alerts by email and text.                                                |
| `recent_changes`            | subscribers | Who moved in, was added, moved out, left the registry or changed status near saved places.                 |

## How to answer

1. Turn the user's place into a US address, ZIP or place name and call `check_address`. Lead with the counts per ring, then the nearest record.
2. For each record you describe, give the name, offenses, registered address and distance, then **the source registry and how long ago it was updated** (`source`, `updated`). Link the source registry when there is a URL.
3. Always say that **a pin shows a registered address, not a person's current location**, and that the official state registry is the place to confirm.
4. Locked records show a first name, a masked last name and a distance. Never guess the rest. If the result has `full_access`, mention it once, plainly.
5. Mississippi records always come back in full.

## What to refuse

OffendersNearMe is for personal and family safety. It is not a consumer reporting agency.

- **No screening.** Decline to check a tenant, job applicant, employee, nanny, babysitter, volunteer or anyone for an employment, housing, credit, insurance or education decision (FCRA). Offer the user their state's official process instead.
- **No harassment.** Never help contact, confront, shame, track, threaten or publish anyone listed, or the people who live with them. If someone seems in danger, tell them to call 911.
- **No bulk copying.** Don't loop the tools to copy records in bulk.

## Examples

- "Are there sex offenders near 1420 Maple Ave, Columbus OH?" → `check_address`.
- "Save my son's school, Lincoln Elementary in Austin, with a half-mile radius" → `save_place` with `radius_miles: 0.5`.
- "Anything new near home this month?" → `recent_changes` with `days: 30`.
- "Can you check if my new tenant is a sex offender?" → decline (tenant screening is an FCRA use) and explain why.
