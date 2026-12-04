# Career Intelligence Agent

I built a Python command-line system that turns job postings from multiple sources into a shortlist I can review. It keeps the source of each posting and the evidence behind a match visible, so I can judge whether a role is worth pursuing.

## How it works

- **Discover and verify.** Source adapters collect postings from employer career pages and applicant tracking systems. The pipeline keeps source links and consolidates duplicate sightings into one opportunity.

- **Rank and explain.** The scoring pipeline compares postings with configurable career criteria and reviewed experience. Digests and role dossiers surface the reasons for a match and the gaps that need checking.

- **Run and review.** Scheduled scans use resumable checkpoints. Reports and a private review dashboard support shortlisting and application preparation, with submission decisions left to the applicant.

## Testing

A deterministic test workflow uses fictional postings and evidence in a separate SQLite database. It can exercise ingestion, source-health checks, reporting, dossier generation, and application preparation without a live account or API key.

The implementation, private dashboard, and personal job-search records are kept private. This repository contains the public case study.
A Python pipeline for discovering, verifying, and deduplicating job postings, prioritizing roles, and generating review reports.
