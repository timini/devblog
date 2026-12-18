---
title: "Origin: the public register of human-made music"
date: 2026-12-18
kind: "Web app"
status: "Live"
summary: An open provenance register for human-made music keyed to MusicBrainz UUIDs and ISRCs, pre-loaded with 39.6M pre-2023 works on Cloudflare Workers, D1, and sharded R2 for $0/mo.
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

- **Edge runtime (`@origin/worker`).** A self-contained 141 KB minified ESM Cloudflare Worker (`esbuild`) renders EN/FR server-side HTML pages using the design tokens and component stylesheets from `@pulse/ui` (`packages/ui`) and serves all CORS-enabled `/api/v1/*` JSON and RFC 4180 CSV endpoints.
- **Edge ledger (Cloudflare D1).** Signed claims, open disputes, append-only verification events, cached streaming links, and playlist audits live in SQLite at the edge (`origin-db`).
- **Pre-2023 legacy archive (Cloudflare R2 — $0/month).** Every work released before `2023-01-01` (`39,600,821` MusicBrainz entries across `1,966,266` artists, `3,630,659` release groups, `34,003,896` recordings, and `5,309,872` ISRCs from dump `20261216-002810`) is compiled monthly by a GitHub Actions DuckDB ETL pipeline streaming CC0 MusicBrainz fullexport dumps into `6,009` gzipped 3-character prefix TSV shards (`mbid/<hex3>.tsv.gz` and `isrc/<prefix3>.tsv.gz`) in Cloudflare R2 (`origin-legacy-catalog`). Workers check D1 first and fall back to R2 sub-millisecond edge reads so signed claims and disputes always take precedence while keeping monthly storage and zero-egress reads on Cloudflare's free tier.
- **Infrastructure as Code (Terraform).** Live Cloudflare infrastructure (D1 `origin-db`, R2 `origin-legacy-catalog`, and Worker `origin-music`) is defined under `infra/terraform/cloudflare/`.
- **Live catalog passthrough.** Search (`artist`, `release-group`, `recording`, `ISRC`, or streaming URL) and entity dossiers also query MusicBrainz WS2 and Cover Art Archive live when enriching dossiers or looking up post-2022 releases.

## Open data by default

All public register exports (`/api/v1/register` JSON and `/api/v1/export.csv`) and catalog mappings are dedicated to the public domain under CC0 1.0, and the seal marks (`Registered`, `Legacy`, `Disputed`) can be downloaded directly as standalone SVG badges from `/charter`.
