# ReelScribe — Product Requirements Document

**Version:** 1.0  
**Status:** Draft  
**Last Updated:** April 2025

---

## Overview

ReelScribe is a SaaS web application that allows users to analyze any public Instagram creator's Reels library. A user pastes a profile URL, selects a time window, and the platform automatically fetches, transcribes, and analyzes every reel — delivering transcripts, AI summaries, hook categorization, and a content strategy report.

The core value proposition is turning a competitor's or creator's spoken video content into structured, actionable intelligence.

---

## Problem Statement

Content creators, marketers, and agencies spend significant time manually watching and noting patterns from Instagram Reels. There is no efficient way to extract, organize, or analyze the spoken content of reels at scale. Studying what makes top creators successful — their hooks, structures, topics, posting rhythms — currently requires hours of manual work with no systematic output.

---

## Target Users

| Segment | Primary Need |
|---|---|
| Content Creators & Influencers | Understand what hooks and content structures perform best by studying competitor accounts |
| Social Media Agencies | Deliver competitive intelligence to clients at scale across multiple profiles |
| Brands & Marketers | Monitor influencer content, track messaging patterns, identify viral structures |
| Researchers & Journalists | Archive, search, and cite spoken content from Reels for reporting or academic study |

---

## Core User Flow

1. User lands on a public-facing homepage and enters an Instagram profile URL.
2. User selects a time window for reel retrieval (e.g. past week, month, 6 months, 2 years).
3. The system fetches the profile, extracts audio from each reel, and runs transcription.
4. A processing screen shows live progress across pipeline stages.
5. On completion, the user enters a dashboard with four functional sections.

---

## Key Features

### 1. Reels Library

The central workspace. Displays all transcribed reels from the analyzed profile in a searchable, filterable list. Each reel opens a detailed view with four sub-sections:

**Overview**
- Performance stats: views, engagement rate, shares, watch-through percentage
- Transcript preview with highlighted opening hook
- AI-generated summary including identified hook type and content angle

**Transcript**
- Full timestamped transcript of the reel
- Copyable and downloadable as plain text

**Scripts**
- AI-regenerated script variants based on the original reel's transcript
- Each variant includes a hook, body, and CTA
- Two variants available on free tier; third locked behind paid plan

**Analysis**
- Structured breakdown of content attributes: hook type, opening frame, narrative structure, pacing, CTA type
- Performance benchmarks versus account averages
- Pattern reuse potential and replicability score

**Filtering**
- Filter reel list by hook type: counterintuitive, POV, question, command, story
- Filter by performance tier: top performed, all

---

### 2. Strategy Report

An auto-generated strategic overview of the analyzed profile.

**Aggregate KPIs**
- Average views per reel
- Posting frequency
- Average reel length

**Hook Analysis**
- Hook type ranking by usage frequency
- Average performance per hook type

**Content Intelligence**
- Topic distribution map showing dominant content themes
- Posting cadence heatmap across days of the week
- Inferred primary audience segment
- Peak engagement windows
- Content tone classification
- Average hook length

**AI Recommendations**
- Specific, actionable recommendations derived from the analyzed account
- Surfacing replicable patterns unique to that creator's top content

> The full report is gated behind the Pro plan. Free users see a limited preview.

---

### 3. Hook Library

A categorized collection of every hook extracted from the analyzed profile's reels.

- Hooks grouped by type and sorted by average performance of reels using that pattern
- Each category shows number of reels, average view count, and 2–3 verbatim example hook lines
- Single-click copy for any hook
- Categories beyond the top five are locked on the free tier

---

### 4. Script Generator

A tool for generating new script variants inspired by the analyzed profile's content.

**Inputs**
- Source reel selector
- Hook type (counterintuitive, question, POV, command, story)
- Tone (direct, conversational, inspirational, educational)
- Target length (30s, 60s, 90s)
- Optional freeform context field

**Output**
- Three script variants, each with distinct hook, body, and CTA
- Variants A and B available on free tier
- Variant C requires Pro subscription

---

## Freemium Model

| Feature | Free | Pro ($19/mo) |
|---|---|---|
| Profiles | 1 | Up to 5 |
| Reels per profile | 5 | Unlimited |
| Transcript + AI summary | ✓ | ✓ |
| Script regeneration | 2 variants | 3 variants |
| Strategy report | Preview only | Full access |
| Hook library | Top 5 categories | All categories |
| Competitor comparison | — | ✓ |
| Content calendar suggestions | — | ✓ |
| PDF export | — | ✓ |

---

## Processing Pipeline

The system runs five sequential stages per batch job:

| Stage | Description |
|---|---|
| 1. Profile fetch | Discover and queue all reels within the selected time window |
| 2. Audio extraction | Isolate audio track from each reel |
| 3. Transcription | Speech-to-text with timestamp alignment, 50+ languages supported |
| 4. Hook classification | AI categorization of each reel's opening hook by type and structure |
| 5. Strategy analysis | Aggregate analysis across the full reel set to generate the strategy report |

A live processing screen communicates progress through each stage with per-reel status indicators.

---

## Out of Scope — V1

- Private Instagram profiles
- Direct Instagram posting or scheduling
- Video downloads
- Support for platforms other than Instagram
- Real-time team collaboration or shared workspaces

---

## Success Metrics

| Metric | Target |
|---|---|
| Activation rate | % of users who complete their first profile analysis |
| Free-to-paid conversion | Primary growth KPI |
| Reels analyzed per active user / week | Engagement depth signal |
| Time-to-first-transcript | Under 10 seconds per reel |
| Transcription accuracy | 99% on clear audio |

---

## Constraints & Assumptions

- The application only works with publicly accessible Instagram profiles.
- Transcription accuracy may vary on audio with heavy background music, strong accents, or very fast speech.
- Language detection is automatic; no manual language selection required.
- All data processing happens server-side; users do not need to install anything.

---

*This document describes product behavior and user value only. Visual design, technical architecture, and implementation approach are left entirely to the discretion of the team building the product.*
