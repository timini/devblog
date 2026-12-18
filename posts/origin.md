---
title: "Origin: the public register of human-made music"
date: 2026-12-18
kind: "Web app"
status: "Live"
summary: An open provenance register for human-made music keyed to MusicBrainz UUIDs and ISRCs, running on Cloudflare Workers and D1 for $0/mo with a public CC0 REST API and CSV feed.
links:
  - label: "Live site"
    url: "https://origin-music.tim-5f9.workers.dev"
  - label: "API playground"
    url: "https://origin-music.tim-5f9.workers.dev/api-docs"
  - label: "Repository"
    url: "https://github.com/timini/origin"
---

Streaming queues are filling up with synthetic filler, while acoustic "AI detector" models routinely flag sparse ambient, tape-recorded, or heavily processed human music as generated. Origin takes a different tack: instead of guessing from a waveform, it records verifiable studio provenance against open music identifiers and puts every claim, witness, and dispute on a public ledger.

## Why open identifiers matter

Origin never mints a closed ID scheme. Every record is anchored to a canonical [MusicBrainz](https://musicbrainz.org) UUID (`mbid`) or an ISO 3901 ISRC code:

- **Four public states.** Entries resolve to **Registered** (a signed Charter §4.2.2 human-origin attestation backed by a studio witness or session notes), **Pre-2023 Legacy** (automatically inferred when documented release history predates `2023-01-01`), **No human signatory** (the neutral default for recent unfiled releases), or **Under dispute** (a public counter-claim logged with rationale and evidence links).
- **Precedence rules that hold up.** An open dispute always overrides a claim or legacy ruling, and a signed artist claim overrides baseline ETL legacy inference. Every state transition appends an immutable row to `verification_events`.
- **Deep-link resolution.** Artist, release-group, and recording dossiers extract Spotify, Bandcamp, YouTube Music, Discogs, and Wikidata URLs from MusicBrainz relations and resolve Apple Music links via the iTunes Search API, caching resolved URLs in D1 so repeat lookups don't hit upstream APIs.
- **Quarterly playlist audits.** The Audits section publishes reproducible track-by-track provenance checks of editorial streaming playlists alongside a batch ISRC/MBID checker UI backed by `/api/v1/works/:id`.

## Architecture & $0/month hosting

Early ADRs sketched a GCP stack (BigQuery + Firestore + Firebase App Hosting + an always-on MeiliSearch node) at roughly $62–$70/month before a single user arrived. The `infra/terraform/` blueprints remain in the repo for future warehouse scale, while launch runs on Cloudflare's free tier for **$0/month**:

- **Edge runtime (`@origin/worker`).** A self-contained 138 KB minified ESM Cloudflare Worker (`esbuild`) renders EN/FR server-side HTML pages using the design tokens and component stylesheets from `@pulse/ui` (`packages/ui`) and serves all CORS-enabled `/api/v1/*` JSON and RFC 4180 CSV endpoints.
- **Edge ledger (Cloudflare D1).** Badges, signed claims, open disputes, append-only verification events, cached streaming links, and playlist audits live in SQLite at the edge (`origin-db`).
- **Live catalog passthrough.** Search (`artist`, `release-group`, `recording`, `ISRC`, or streaming URL) and entity dossiers query MusicBrainz WS2 and Cover Art Archive live at request time and overlay D1 verification status in parallel, degrading gracefully to local register matches if MusicBrainz rate-limits.

## Open data by default

All public register exports (`/api/v1/register` JSON and `/api/v1/export.csv`) and catalog mappings are dedicated to the public domain under CC0 1.0, and the seal marks (`Registered`, `Legacy`, `Disputed`) can be downloaded directly as standalone SVG badges from `/charter`.
