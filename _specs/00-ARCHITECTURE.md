# ARCHITECTURE & DESIGN

## 1. System Overview
- **Project Name:** LeadGuard Monolith
- **Pattern:** Layered Modular Monolith
- **Primary Goal:** High-fidelity lead capture with zero-drift validation
- **Core Technologies:** TypeScript, Vanilla JavaScript, Node.js, SQLite
- **Deployment Target:** Local
- **Key Features:**
  - Real-time lead validation
  - Modular architecture for easy feature toggling
  - Comprehensive logging and error handling
- **Backend Modules:** Organized by domain. Each module encapsulates its own routes, controllers, and schemas
- **Programming Paradigm:** Functional Programming with emphasis on pure functions and immutability. Arrow functions preferred
- **Frontend Assets:** Separated by responsibility (Styles, Logic, Structure)

## 2. Strict Project File Map
- **Root Directory Structure:**
```text
.
├── _specs/
├── server/
│   ├── src/
│   │   ├── modules/
│   │   │   └── leads/           # Leads Domain Module
│   │   │       ├── leads.controller.ts
│   │   │       ├── leads.routes.ts
│   │   │       └── leads.schema.ts
│   │   ├── shared/              # Cross-domain logic
│   │   │   └── middleware/
│   │   │       └── error.handler.ts
│   │   └── index.ts             # Server Composition Root
│   ├── tsconfig.json
│   └── package.json
├── public/
│   ├── assets/
│   │   ├── css/
│   │   └── js/
│   └── index.html
└── .env
```

## 3. Visual Identity & Design System

### 3.1 Design Style: "Modern SaaS Clean"
- **Vibe:** Professional, trustworthy, and minimalist
- **Inspiration:** Tailwind UI / Linear
- **Atmosphere:** Optional dark mode or light mode with high contrast
- **UI Elements:** Soft rounded borders (6px), subtle shadows for depth
- **Spacing:** Consistent spacing scale (4px, 8px, 16px, 24px, 32px)
- **Libs:** No external UI libraries. Fully custom with pure CSS and design tokens

### 3.2 Design Tokens (CSS Variables)
- **Palette:**
  - `--brand-primary`: `#6366f1` (Indigo 500)
  - `--brand-hover`: `#4f46e5` (Indigo 600)
  - `--bg-main`: `#f8fafc` (Slate 50)
  - `--bg-card`: `#ffffff`
  - `--text-main`: `#0f172a` (Slate 900)
  - `--text-muted`: `#64748b` (Slate 500)
  - `--border-color`: `#e2e8f0` (Slate 200)
  - `--status-error`: `#ef4444` (Red 500)
  - `--status-success`: `#10b981` (Emerald 500)

### 3.3 Typography
- **Primary Font:** `Inter`, sans-serif (via Google Fonts)
- **Weights:** Regular (400), Medium (500), Semi-bold (600)
- **Scale:**
  - `h1`: 1.875rem (30px) | Bold
  - `label`: 0.875rem (14px) | Medium
  - `body`: 1rem (16px) | Regular
  - `error-msg`: 0.75rem (12px) | Regular

### 3.4 Layout & Components (UI Rules)
- **Containers:** Max-width `450px` for the form, centered on screen
- **Inputs:**
  - Height: `42px`
  - Border: `1px solid var(--border-color)`
  - Focus State: `2px solid var(--brand-primary)` with ring-offset
- **Buttons:**
  - Full width
  - Transition: `background-color 0.2s ease-in-out`
  - Cursor: `pointer`
- **Feedback:** Inputs with errors must change border color to `--status-error`
- **Responsive Design:** Mobile-first approach with breakpoints at 640px, 768px, 1024px, and 1280px
- **Color Palette Rule:** Only the defined design tokens may be used
- **Layout Rule:** All containers must use CSS Grid or Flexbox. No absolute positioning for layout

## 4. Error Strategy (Kiro-style)
- **Centralized Handling:** Every operation must be wrapped in a try/catch that maps to a `UnifiedError` interface
- **Fail Fast:** Validation must occur at the edge (middleware) before any business logic
