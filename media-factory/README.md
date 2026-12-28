# BIORICHEBRAIN Media Factory (pilot)

This is a safe, isolated pilot for the BIORICHEBRAIN content-production system. It does not modify the existing orchestrator and does not publish to any account until OAuth/API credentials are deliberately configured and a human approves the release.

## Production flow

1. **Brief intake** — campaign, product, audience, platform, language, claims and source assets.
2. **Research** — collect sources and competitor/topic signals; keep citations with each factual claim.
3. **Script** — produce a master script plus platform-specific captions, title, description, tags and CTA.
4. **Asset production** — OpenArt or approved local models; Piper/approved TTS; licensed music and stock only.
5. **Assembly** — FFmpeg + Remotion; render 9:16 Shorts/Reels/TikTok and 16:9 YouTube.
6. **QA** — media integrity, audio peaks, subtitle timing, brand consistency, rights and claims review.
7. **Approval gate** — required for all commercial/product claims and before first publishing to each destination.
8. **Distribution** — YouTube Data API, Metricool-supported channels, and approved platform APIs.
9. **Analytics** — ingest views, watch time, retention, clicks and conversions; use results to inform the next brief.

## Initial BIORICHEBRAIN content pillars

- Factory and process: real production footage only; never fabricate facility footage or certifications.
- FermExtract™ science: explain process and evidence with source references; distinguish research hypotheses from validated effects.
- Product education: ingredients, formulation, usage directions exactly as approved on the label.
- Brand story: founders, quality system, packaging and behind-the-scenes.
- Educational shorts: mushrooms, botanicals, extraction and responsible supplement literacy.

## Local services

- n8n + PostgreSQL: workflow orchestration and persistent workflow state.
- Python worker: script/metadata validation and job hand-off.
- FFmpeg: transcode, normalize, combine audio and burn subtitles.
- Remotion: repeatable branded motion graphics.
- Piper: optional offline narration.
- OpenArt: optional cloud generation; generation consumes account credits.
- YouTube Data API / Metricool: publishing and analytics after account authorization.

## Local start

1. Copy `.env.example` to `.env` and set unique secrets locally.
2. Run `docker compose up -d` from this directory.
3. Open n8n at `http://localhost:5678` and complete the initial owner setup.
4. Keep the instance local or behind a properly secured reverse proxy. Do not expose port 5678 publicly.
5. Configure OAuth credentials inside n8n's credential store; never commit them.
6. Keep publishing disabled until a test upload is private/unlisted and the channel owner approves the workflow.

## Important boundaries

- No passwords, OAuth tokens, API keys or personal account data belong in Git.
- No automatic health claims, disease claims, guaranteed outcomes, fabricated testimonials, or fake factory footage.
- Do not use music/stock without a documented license.
- Default publication state is **DRAFT / PRIVATE**. Public publishing requires a separate approval step.
- Platform availability, API access, region restrictions and commercial terms must be verified per account.

## Current pilot status

- [x] Isolated Git branch and design scaffold.
- [x] Human approval and claim-review gates specified.
- [ ] Local Windows 11 Docker/worker installation.
- [ ] n8n first-run owner setup and encryption key.
- [ ] YouTube OAuth and private test upload.
- [ ] Metricool / Canva / vidIQ account connections.
- [ ] Real brand assets and approved product claim library.
- [ ] End-to-end test and monitoring.

This repository change is a blueprint, not a claim that the user's PC or social accounts have been configured.
