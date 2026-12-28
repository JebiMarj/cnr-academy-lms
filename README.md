# Create & Reach Academy LMS

Standalone interactive LMS prototype for Create & Reach Academy. The entire experience lives in a single `index.html` file: no build step, no server-side code, and no extra assets.

## Module 1: Company Profile

This prototype covers **Module 1: Company Profile** as a five-lesson onboarding path:

1. Welcome & The Create & Reach Story
2. Vision, Mission & Core Values
3. Meet Our Leadership Team
4. Services, Global Reach & Tools
5. Company Culture, Community & Impact

Each lesson includes a **26-slide narrated Story Player**, **interactive activities**, and a knowledge check. A **circular progress wheel** in the sidebar and top bar tracks completion. **Strict lesson locking** keeps later lessons closed until the current one is finished. Completing all five lessons unlocks a printable **completion certificate**.

Progress is stored in the browser (`localStorage`) so a trainee can resume on the same device.

## Demonstration login

Visitors first see a branded sign-in screen. This is a visual demonstration only: any email and password (or empty fields) open the existing lessons. Typed values are not stored, submitted, or checked against accounts.

The login gate and the full lesson experience share the same **Luminous Pearl & Iridescent Crystal** design: pearl backdrop, frosted glass panels, rose-to-gold actions, and iridescent accent borders.

## Deploy as a static site

This repo deploys directly as a static site:

- **Publish directory:** `.`
- **Build command:** none (leave empty)

No install or compile step is required. Serve the repository root and open `index.html`.
