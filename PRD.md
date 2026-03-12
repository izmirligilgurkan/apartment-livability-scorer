# Apartment Livability Scorer — PRD

## Overview
A personal, no-backend tool to objectively evaluate apartments during a housing search.

## Goals
- Define personal, weighted scoring criteria
- Score multiple apartments and compare visually
- Fully client-side: no login, no server, no data sent anywhere
- Fast on mobile (users tour apartments and score on-the-go)
- Export/share results with housemates or partners

## Non-Goals
- No listing discovery
- No crowd-sourced reviews
- No persistent cloud storage
- No user accounts
- Web only (responsive, no native app)

## Core Features

### 4.1 Criteria Builder
- Each criterion: name, weight (1–5), optional description/note
- Default criteria pre-loaded: Price, Location, Natural Light, Noise Level, Storage, Laundry, Pet Policy, Commute, Building Security
- Users can remove, rename, reorder, or add criteria
- Setup must take < 2 minutes with defaults

### 4.2 Apartment Entry
- Nickname or address (required), monthly rent (optional), notes (free text)
- Score per criterion (1–10 slider)
- Optional photo upload (base64 in localStorage)
- Scoring a new apartment: < 5 minutes

### 4.3 Livability Score Calculation
- Weighted average: Score = Σ(criterion_score × criterion_weight) / Σ(criterion_weights)
- Output: 0–10 scale, one decimal
- Optional Value Score = Livability Score / monthly rent

### 4.4 Comparison Dashboard
- Side-by-side card view sorted by Livability Score
- Radar/spider chart per apartment
- Bar chart comparing all apartments per criterion
- Winner per criterion highlighted
- Color-coded: green (8–10), yellow (5–7), red (1–4)

### 4.5 Export & Share
- Export to PDF (jsPDF + html2canvas)
- Export to CSV
- Share link (JSON state in URL fragment)
- Copy-to-clipboard formatted summary

## Tech Stack
- **Framework**: Vanilla JS or React (no build step, via CDN)
- **Styling**: Tailwind CSS (CDN)
- **Charts**: Chart.js (CDN) — radar + bar
- **Storage**: localStorage (no server, no DB)
- **PDF**: jsPDF + html2canvas (CDN)
- **Hosting**: Static file (GitHub Pages / Netlify / Vercel)

## Data Model (localStorage key: `livability_state`)
```json
{
  "criteria": [{ "id": "", "name": "", "weight": 3, "description": "" }],
  "apartments": [{ "id": "", "nickname": "", "rent": 0, "notes": "", "photo": "", "scores": { "criterionId": 5 } }],
  "version": "1.0"
}
```

## MVP Scope
- ✅ Criteria builder with weights
- ✅ Add & score apartments
- ✅ Weighted livability score
- ✅ Comparison bar chart
- ✅ Radar chart per apartment
- ✅ Export to CSV
- ✅ Export to PDF

## Post-MVP
- Share via URL fragment
- Photo uploads
- Value Score (score/rent)
- Commute time API integration

## Default Criteria (weight 3 each)
Monthly Rent, Location & Neighborhood, Natural Light, Noise Level, Kitchen & Appliances, Storage Space, Laundry Access, Pet Policy, Commute Time, Building Security

## Success Metrics
- Time to score first apartment: < 5 minutes
- Bounce rate: < 40%
- Export rate (2+ apts): > 25%
- Lighthouse Performance: > 90 on mobile
- Lighthouse Accessibility: > 95
