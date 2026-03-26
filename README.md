# ScholarLink

**Connecting South Sudan's students to global scholarship opportunities.**

ScholarLink is a free, accessible web platform that helps students in South Sudan discover, prepare for, and apply to international scholarships — including an SMS-based access channel for users with limited internet connectivity.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [SMS Access](#sms-access)
- [Scholarship Data](#scholarship-data)
- [Design System](#design-system)
- [Mission & Context](#mission--context)
- [Contact](#contact)

---

## Overview

South Sudan has one of the lowest tertiary education enrollment rates in the world (around 7%), compounded by less than 30% internet penetration. ScholarLink addresses this gap by:

- Aggregating and verifying scholarship opportunities relevant to South Sudanese students
- Providing step-by-step application guides
- Offering an SMS-based interface so students on feature phones with no internet can still access scholarship information

The platform is intentionally lightweight — no frameworks, no build tools, no backend — so it loads fast on slow connections and can be hosted anywhere.

---

## Features

### Scholarship Discovery
- Browse a curated list of verified scholarships with organization, deadline, field of study, and coverage level
- See urgency badges for scholarships closing soon and a live countdown of days remaining
- Summary statistics: total active scholarships, closing this month, and more

### Search & Filtering
- Full-text search across scholarship name, field, and country
- Filter by field of study: Science, Engineering, Business, Arts, Law
- Filter by coverage type: Full Scholarship, Partial Scholarship

### Application Guides
- Step-by-step guides for specific scholarships (e.g., Mastercard Foundation Scholars Program)
- Visual progress tracker showing current step and overall completion
- Detailed checklist of required documents and tips per step

### SMS Access
- Students without internet can SMS keywords to a shortcode to receive scholarship info
- Supported keywords: `SCHOLAR`, `URGENT`, `GUIDE`, `REMIND`, `STOP`
- SMS conversation mockup included to demonstrate the UX flow

### About & Impact
- Founder profile and mission statement
- Key impact metrics displayed prominently

---

## Tech Stack

| Layer      | Technology                              |
|------------|-----------------------------------------|
| Markup     | HTML5 (semantic elements)               |
| Styling    | CSS3 (custom properties, Flexbox, Grid) |
| Scripting  | Vanilla JavaScript (ES6+)               |
| Fonts      | Google Fonts — Syne, DM Sans            |
| Browser API| Intersection Observer (nav highlighting)|

No build tools, no package manager, no dependencies to install.

---

## Project Structure

```
ScholarLink/
├── index.html      # Complete single-page application markup
├── styles.css      # All styles — variables, layout, components, responsive
├── script.js       # Minimal JS — nav highlighting, filters, search
└── README.md
```

### Key Sections in `index.html`

| Section              | Purpose                                         |
|----------------------|-------------------------------------------------|
| `#hero`              | Landing headline and call-to-action             |
| Stats strip          | Key numbers (143 scholarships, 7 closing, etc.) |
| `#how-it-works`      | 3-step process: Discover → Prepare → Apply      |
| `#scholarships`      | Browse, search, and filter scholarships         |
| `#guide`             | Application guide with step progress tracker    |
| `#sms`               | SMS access instructions and mockup              |
| `#about`             | Mission, founder info, impact statistics        |
| `#contact`           | Contact details and footer links                |

---

## Getting Started

### Prerequisites

None. This is a static website — just a browser is required.

### Run Locally

**Option 1 — Open directly:**
```bash
open /path/to/ScholarLink/index.html
```

**Option 2 — Local HTTP server (recommended):**
```bash
cd ScholarLink
python3 -m http.server 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

**Option 3 — VS Code Live Server:**
Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension, right-click `index.html`, and select **Open with Live Server**.

### Deploy

Because there is no build step, deployment is as simple as copying the three files to any static host:

- **GitHub Pages**: push to a repo and enable Pages on the `main` branch
- **Netlify / Vercel**: drag and drop the project folder
- **Any web server**: upload `index.html`, `styles.css`, and `script.js` to your document root

---

## SMS Access

ScholarLink provides an SMS interface for students in areas with limited internet access.

| Keyword    | Response                                              |
|------------|-------------------------------------------------------|
| `SCHOLAR`  | List of current top scholarships                      |
| `URGENT`   | Scholarships with deadlines within 30 days            |
| `GUIDE`    | Step-by-step application guide for a scholarship      |
| `REMIND`   | Set a deadline reminder for a chosen scholarship      |
| `STOP`     | Unsubscribe from all SMS notifications                |

SMS to: **1234** | Contact: hello@scholarlink.org

---

## Scholarship Data

All scholarship data is currently hardcoded in `index.html`. Included examples:

| Scholarship                                      | Organization               | Coverage |
|--------------------------------------------------|----------------------------|----------|
| Mastercard Foundation Scholars Program 2026      | Mastercard Foundation       | Full     |
| AfDB Young Professionals Program 2026            | African Development Bank    | Full     |
| DAAD Development-Related Postgraduate Courses    | DAAD Germany                | Full     |
| Aga Khan Foundation International Scholarship    | Aga Khan Foundation         | Partial  |
| Commonwealth Masters Scholarship                 | Commonwealth Scholarship    | Full     |

To add more scholarships, edit the scholarship card HTML in `index.html` following the existing card structure.

---

## Design System

### Color Palette

| Name    | Hex       | Usage                          |
|---------|-----------|--------------------------------|
| Navy    | `#0D1B2A` | Primary background, headings   |
| Teal    | `#0B7A75` | Primary accent, links, CTAs    |
| Gold    | `#F4A025` | Highlights, deadlines          |
| Green   | `#2DC653` | Success states, open badges    |
| Red     | `#E63946` | Urgency, closing-soon badges   |
| Purple  | `#9B5DE5` | Secondary accents              |

### Typography

- **Headings**: Syne (Google Fonts)
- **Body**: DM Sans (Google Fonts)

### Responsive Design

- Mobile-first layout
- Breakpoint at `768px` for tablet/desktop adaptations
- Flexible grid and flexbox throughout

---

## Mission & Context

ScholarLink was created by **Jongkuch Isaac Chol Anyar** (BSc Software Engineering) as part of the Virtual Internship Simulation (VIS) program at African Leadership University.

The project targets a critical gap: thousands of qualified South Sudanese students miss out on fully-funded international scholarships each year — not due to lack of merit, but lack of access to information. ScholarLink is free, always will be, and is designed to work even on slow or intermittent connections.

> "We believe every South Sudanese student deserves access to global educational opportunities, regardless of their internet access or financial situation."

---

## Contact

- **Email**: hello@scholarlink.org
- **SMS Shortcode**: 1234
- **Website**: [ScholarLink](index.html)

---

*ScholarLink — Always Free. Always Accessible.*
