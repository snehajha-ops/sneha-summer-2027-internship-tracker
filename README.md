# Sneha's Summer 2027 Internship Tracker

Interactive tracker for Summer 2027 internship applications across the US.

Tracks:
- Healthcare Operations
- Project / Program Management
- Data / Business Analytics

Each application in `applications.json` appears as a card with a progress bar:
Saved → Applying → Applied → Assessment → Interview → Offer
(with Rejected / Withdrawn as end states).

## Updating
Add entries to the `applications` array in `applications.json` with:
`id`, `company`, `role`, `track`, `location`, `dateApplied`, `status`, `link`, `deadline`, `notes`.
Set `updatedAt` to the current date. GitHub Pages redeploys automatically on push to `main`.

Manual entries added through the page form are stored only in that browser's local storage.
