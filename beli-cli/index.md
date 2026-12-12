---
layout: home

hero:
  name: beli-cli
  image:
    src: /beli-cli-icon.webp
    alt: beli-cli
  text: Beli CLI
  tagline: Local, agent-friendly command-line tool for Beli. Search, rank, manage lists, export reviews and photos, and migrate to Google Maps.
  actions:
    - theme: brand
      text: Guide
      link: /beli-cli/COMMANDS
    - theme: alt
      text: GitHub
      link: https://github.com/thedavidweng/beli-cli

features:
  - icon: lucide:search
    title: Search & Discovery
    details: Search venues, cuisines, neighborhoods, and lists, and browse trending places, recommended dishes, and venue photos.
  - icon: lucide:list-ordered
    title: Rankings & Lists
    details: Manage rankings, Want-to-Try bookmarks, review notes, visit dates, photos, guides, and curated lists.
  - icon: lucide:hard-drive-download
    title: Export & Backup
    details: Export every venue with its Google place_id, notes, and full-resolution photos to export.json, reviews.csv, and photos/.
  - icon: lucide:map-pin
    title: Google Maps Migration
    details: An offline gmaps-helper.html dashboard and beli gmaps assist help move reviews to Google Maps.
  - icon: lucide:shield-check
    title: Safety Model
    details: --read-only, --dry-run, and --confirm gates on every remote write or delete, plus a local JSONL mutation audit log.
  - icon: lucide:bot
    title: Agent-First Design
    details: Standardized JSON envelope, distinct stdout/stderr, typed error codes, and predictable exit codes.
---

## Quick Start

```bash
# Install
go install github.com/thedavidweng/beli-cli/cmd/beli@latest

# Check your environment and sign in
beli doctor
beli auth login --bw-item beliapp.co

# Use
beli search "ramen" --city "Vancouver, BC"
beli rankings list --has-notes --min-score 8.5
beli export --out ./exports/my-beli
```

## Key Commands

| Command | Description |
|---------|-------------|
| `beli search` | Search venues, cuisines, neighborhoods, and lists |
| `beli place` | Venue details, recommended dishes, and photos |
| `beli rankings list` | List rankings with filters |
| `beli bookmarks add` | Add a venue to Want-to-Try |
| `beli notes set` | Write or update a review note |
| `beli export` | Back up venues, notes, and full-resolution photos |
| `beli gmaps assist` | Walk through moving reviews to Google Maps |
| `beli api` | Authenticated passthrough for any Beli endpoint |
