# DriveLine — Lead Engine for HSR Motors

> *Never let a lead go cold.*

A product design submission for the **DeltaX Product Associate** assignment. DriveLine is a desktop web application concept that replaces HSR Motors' lead-tracking spreadsheet with a real-time, collaborative CRM built around one insight: **in car sales, the dealership that reaches an interested buyer first usually wins the sale.**

---

## The problem

HSR Motors, a car dealership, collects leads from Facebook, Google, X/Twitter, its website and offline events into a shared spreadsheet. That spreadsheet quietly loses money: no real-time collaboration, no lead ownership, no follow-up enforcement, no duplicate detection, and no visibility into which ad channels actually convert. DriveLine fixes the spreadsheet's fatal flaws first (collaboration, auto-assignment, speed-to-lead), then layers intelligence on top (AI lead scoring, source ROI, automated first-touch).

## Users

| Persona | Goal | What DriveLine gives them |
|---|---|---|
| **Sales Executive** | Call leads, qualify, update status | A ranked call queue, click-to-call, one-tap logging, follow-up reminders |
| **Business Manager** | Understand and analyse lead data | A live dashboard: conversion, speed-to-lead, ad-source ROI, team leaderboard |

---

## The four screens

| # | Screen | Purpose |
|---|--------|---------|
| 1 | **Lead Listing** | Live, filterable list of every lead with a Smart Queue, status pills and lead "heat" |
| 2 | **Lead Details** | 360° view of one lead — car interest, activity timeline, Next Best Action |
| 3 | **Lead Management** | Drag-and-drop pipeline (New → Contacted → Qualified → Test Drive → Negotiation → Won) |
| 4 | **Dashboard** | Manager analytics — funnel, speed-to-lead, source ROI, leaderboard |

Preview images live in [`design/images`](design/images).

---

## Key features

- **Smart Queue** — ranked call list (score × SLA urgency × best time to reach)
- **Auto lead assignment** — round-robin, load-balanced, no orphaned leads
- **Instant WhatsApp first-touch** — engages the buyer within seconds of capture
- **AI lead scoring** — Hot / Warm / Cold from intent, budget and timeline
- **Duplicate detection & merge** — across channels, preserving attribution
- **SLA timers & breach escalation** — hot leads never go cold silently
- **360° activity timeline** — auto-captured; survives lead reassignment
- **Source ROI dashboard** — ties ad spend to bookings (cost per qualified lead)

---

## Repository structure

```
.
├── prototype/
│   └── index.html              # Clickable 4-screen prototype (open in a browser)
├── screens/                    # Each screen as a standalone HTML file
│   ├── 01-lead-listing.html
│   ├── 02-lead-details.html
│   ├── 03-lead-management.html
│   └── 04-dashboard.html
├── design/
│   ├── svg/                    # Editable SVGs (import into Figma as layers)
│   └── images/                 # PNG screenshots of each screen
└── submission/
    └── DriveLine_DeltaX_Submission.docx   # Final assignment document
```

## How to view

- **Prototype:** open `prototype/index.html` in any modern browser. Use the left sidebar to switch screens; click a lead row to open its details.
- **Design files:** drag any file from `design/svg/` into Figma to get editable layers.

---

## Design system

- **Type:** Space Grotesk (headings / wordmark) + Inter (body), tabular numerals for data
- **Primary:** `#4F46E5` · **Hot/urgency:** `#F97316` · **Breach:** `#EF4444` · **Won:** `#16A34A`
- **Surface:** `#FFFFFF` on `#F5F6F8` canvas · **Ink:** `#0E1526`
- 8px spacing grid · 12px card radius · Lucide icon set

---

*Built as a product-thinking exercise: every feature is tied to a specific business cost it removes, every screen reduces user effort, and every chart answers a real decision.*
